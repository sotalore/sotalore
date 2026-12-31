# CLAUDE.md

@../hq/AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- Install deps / prep environment: `bin/setup` (idempotent; also preps DB, clears logs/tmp). Add `--skip-server` to avoid launching the dev server, `--reset` to reset the DB.
- Run dev server (Rails only): `bin/rails server`
- Run full test suite: `bundle exec rspec`
- Run a single spec file: `bundle exec rspec spec/path/to/file_spec.rb`
- Run a single test case: `bundle exec rspec spec/path/to/file_spec.rb:LINE`
- Run tests with coverage (SimpleCov, output in `coverage/`): `COVERAGE=1 bundle exec rspec`
- Lint (RuboCop, rubocop-rails-omakase style): `bin/rubocop`
- Security scan (Brakeman): `bin/brakeman`
- Gem security audit: `bin/bundler-audit` (`config/bundler-audit.yml` lists any advisories to ignore)
- Importmap JS dependency audit: `bin/importmap audit`
- Every check, as hosted CI runs them: `bin/ci`
- DB prepare/migrate: `bin/rails db:prepare` / `bin/rails db:migrate`
- `CODING_STANDARDS.md` holds the rules code here follows. Read it before writing or reviewing code, and update it when a change sets or retires a rule.
- `REVIEW.md` holds how code review works here. Read it before reviewing code.

Hosted CI is a GitHub Actions workflow (`.github/workflows/ci.yml`) that runs on pull requests and `main`: RSpec, RuboCop, Brakeman, the gem audit and the importmap audit. `bin/ci` (`config/ci.rb`) runs the same checks locally, and `.harness.yml` lists them for the gem-upgrade harness (`darrenboyd/harness-rb`), except those that need a network. Change all three together. Tests are RSpec only; there is no `test/` directory.

System specs (`spec/system/`) use Capybara with `driven_by(:rack_test)` only — no JS-capable driver is configured, so they can't exercise Stimulus/Turbo behavior.

Do not stage or commit to git unless explicitly requested.

## Architecture

Rails 8.1 monolith (app module `SotaLore`, Ruby 4.0.10) for *SotA Lore* (<www.sotalore.com>), a community item/recipe/crafting database for the game Shroud of the Avatar. Hotwire (Turbo + Stimulus) + Importmap (no Node/webpack build, no `package.json`), Propshaft assets, Tailwind CSS, PostgreSQL, RSpec.

**Views are mid-migration from Haml to Phlex.** Most templates are classic `app/views/**/*.html.haml`, implicitly rendered by action name. A growing subset are Phlex view classes at `app/views/**/*.rb`, namespaced under `Views::` and rendered explicitly (e.g. `render Views::Home::LunarRifts.new`). This is wired in `config/initializers/phlex.rb`, which autoloads `app/views` and `app/components` under custom `Views`/`Components` namespaces (`app/views/base.rb`, `app/components/base.rb`). Reusable Phlex components (icons, tiles) live in `app/components/`.

**Forms are plain-Ruby objects, not ActiveModel-backed AR forms.** `app/forms/` holds form objects (`ApplicationForm`, `RecipeForm`, `PasswordResetForm`) decoupled from ActiveRecord, paired with custom `FormBuilder` subclasses in `app/form_builders/` (`sl_form_builder.rb`, `adm_form_builder.rb`, `basic_form_builder.rb`) used app-wide instead of Rails' default builder.

**No `app/services/` — domain logic is POROs living directly in `app/models/`** alongside ActiveRecord models, with no naming convention distinguishing them (must open the file to tell). Examples: `work_list.rb` (recursive crafting-requirement computation for a `Recipe`), `revision_recorder.rb` (diffs model changes into `Comment` revision records), `astronomy.rb`/`clock.rb`/`constellations.rb`/`sota.rb` (in-game time/astronomy simulation).

**Authentication is hand-rolled, migrated off Devise** (a Devise migration file remains, but the gem is gone). Centered on `Current` (`app/models/current.rb`, an `ActiveSupport::CurrentAttributes` singleton holding `user`/`user_key`/`ip_address`/etc. for the request) and `NullUser` (null-object pattern — `current_user` is never `nil`, check `.null?`/`.not_null?`). `app/controllers/concerns/authentication_support.rb` sets `Current` from signed permanent cookies (`cookies.signed.permanent[:current_user_id]`) each request, and contains a temporary `find_past_devise_user` shim that upgrades legacy Devise/Warden sessions on the fly — a live migration in progress, not dead code. OAuth (Discord only) goes through `omniauth-discord`.

**Authorization via Pundit is enforced globally.** `ApplicationController` (`app/controllers/application_controller.rb`) runs `after_action :verify_authorized` for every request — any new controller action must call a Pundit policy (`authorize`/`policy_scope`) or explicitly `skip_after_action :verify_authorized`. Policies live one-per-resource in `app/policies/`, inheriting `ApplicationPolicy`'s role-gated defaults (`has_role?('root')`).

**AI accounts propose; editors decide.** The API (`app/controllers/api/v1/`, token auth via `ApiToken`) lets AI accounts read the data and propose changes (`Proposal`), which editors accept or reject at ADM → Proposals. Each kind of change is a class in `app/models/proposal_changes.rb` that checks, describes and applies it; add one there to make a new kind proposable, and it shows up in `GET /api/v1/proposal_changes`. **`docs/api.md` is the API's contract** (with the companion app): change it, and its changelog, in the same PR as any change to `/api/v1`, and follow its versioning rule. The project skill `.claude/skills/propose-changes/` tells an agent session how to use the API (the token lives in `~/.config/sotalore/api-token`).

**No background job system.** `app/jobs/` only has the stock `ApplicationJob`; no Sidekiq/Solid Queue/GoodJob/Resque is installed despite Rails-8-generated boilerplate hinting at Solid Queue (`config/puma.rb`'s `plugin :solid_queue if ENV["SOLID_QUEUE_IN_PUMA"]` is dead — the gem isn't in the Gemfile). ActiveJob defaults to the in-process `:async` adapter everywhere; mailers use `.deliver_now`, not `.deliver_later`. Action Cable is configured (`redis` adapter) but has no custom channels, so it's effectively unused.

**Storage and images:** ActiveStorage backed by Cloudflare R2 in production via the standard S3 service adapter (`config/storage.yml`'s `cloudflare_r2` service, `aws-sdk-s3`, credentials from `Rails.application.credentials.r2.*`), local disk in dev/test. Image variants use `image_processing` + `ruby-vips` (libvips), which requires native deps installed via `Aptfile` on Heroku's buildpacks — the team has flip-flopped between vips and ImageMagick/MiniMagick a few times in git history before settling on vips.

**Deployment is on Heroku** (`Procfile`, with a `release` phase that runs `db:migrate`, and `Aptfile` for native deps). `lib/tasks/heroku.rake` has manual `heroku:push`/`heroku:migrate`/etc. tasks. `ApplicationController#redirect_herokuapp_url` permanently redirects any host other than `www.sotalore.com` to it. DigitalOcean was evaluated and abandoned (`DO-MOVE.md`, historical notes only). There's no Dockerfile for the app itself — `docker-compose.yml` only runs a local Postgres container for dev.

**The game plugins and their exports.** The in-game Lua plugins that export data from *Shroud of the Avatar* have their own repos and agents (see `AGENTS.md`): `sotalore/sladmin` (recipe, item catalog, scene finds and game-skill files, for admins) and `sotalore/slskills` (the players' skills code). `sl-lua/` only points there now. **Each plugin's `EXPORT-FORMAT.md` is the contract this app reads**, and only that plugin's agent changes it. Read it before working on anything that imports game data (`RecipeImport`, `GameRecipe`, `GameGroup`, `GameCatalog`, `GameFinds`, `SkillCode` and the `Adm::RecipeImports` pages); its changelog and `git log -p EXPORT-FORMAT.md` in that repo show what changed since the importer last caught up. Real example files are in `spec/fixtures/plugin-examples/`; refresh them when a format changes. Talking the other way, **`docs/FROM-THE-APP.md`** is written by this app for the plugin agents: how the site uses the exports and the site's data model (and requests R1 to R6, from before issues); keep its data model in step when models change. **Requests for a plugin are issues in that plugin's repo** (`gh issue create -R sotalore/sladmin`), not edits to the plugin or its format doc.

**The skill list is code, kept in step with the game by hand.** `app/models/skills-adventuring.json` and `skills-crafting.json` are the site's skills; `rails skills:sync` brings them in step with sl-admin's `sotalore-game-skills.json` (see `GameSkillSync`). It isn't uploaded, so the flow is:

1. The companion compares the game's file with `GET /api/v1/skills` and reports any drift.
2. Darren opens an issue here with the companion's report.
3. The app agent runs `rails skills:fetch` (development only; it copies the file from the game's `Lua` folder on this machine, `~/.config/Catnip Games/Shroud of the Avatar/Lua`, into `spec/fixtures/plugin-examples/`, from the regular client, or `rails 'skills:fetch[qa]'` for the QA client), then `rails skills:sync`. It checks that the changes match the report, runs the specs, and opens a PR that closes the issue. If sync removes a skill, it says to copy the migration that clears removed skills' levels.
4. Darren merges, which deploys.

**Value, merchant price and market price are three different numbers.** Use the game's words. *Value* (`items.value`) is what an NPC merchant pays you for an item. It's the tooltip's "Value" line, set by item catalog imports, and 0 means "No Value". "Merchant pays" gives a range at or below it, lower for a worn item. The catalog file's own `value` field isn't reliable (see `GameCatalog::Entry#tooltip_value`). *Merchant price* (`items.merchant_price`) is what an NPC merchant sells it for. It's entered by hand, and many items have none because only players sell them. *Market price* (`MarketPrice`) is what players trade it for: each user sets their own, and only they see it. `RecipeCost` works out what a recipe costs a user from these: their market price, else the merchant price, else what making it costs (tools aren't counted). Garlic, for example, has a value of 3, a merchant price of 6, and often a market price of 1.2. Never write a bare "price" for one of them; it was `items.price` until 2026-10-23.

**The site shows the game as it is now, not its history.** Delete recipes, items, aliases and comments that are out of date rather than keeping them; nobody needs what something used to be called or how an old recipe looked. The exception is recent change comments (revisions), which tell players something just changed in the game. Archetypes are the main case: the game has one recipe ("Two-handed Sword") whose choices decide what you get, so the site keeps no recipe or item per combination ("Copper Two-Handed Sword with Copper Hilt"); `ArchetypeOptions` works the choices out and `ArchetypeCleanup` finds old per-combination recipes to delete.

**Turbo prefetch stays off.** `<body>` carries `turbo_prefetch: "false"` in all three layouts, because the site runs on the smallest Heroku dyno and prefetch adds a request for every hovered link. Keep it off; prefer changes that cut requests or page weight.

**A "+N" item name doesn't mean crafted.** Some creatures drop +N weapons as loot (elves drop "Elven Woodwind Bow +1"), and those are items in their own right. Only the tooltip's "Crafted by" (the item catalog's `details.crafted`) says an item is crafted; see `GameCatalog::Entry#crafted?`. Stripping "+N" is fine only for an item already known to be crafted, to compare it with its base item.

## Tracking work

Work and conversation live in **GitHub issues** on `sotalore/sotalore` (with `gh`); the repo's docs hold what must be versioned with the code (`docs/FROM-THE-APP.md`, the data model, this file).

- **A plan with several steps gets a tracking issue** (label `tracking`, pinned while it's active) whose sub-issues are the steps. It's where Darren looks to see where things stand, so keep its checklist current. Two are active: sotalore/sotalore#250 (the data model plan: archetypes, collections, facets, effects) and sotalore/sotalore#256 (the materials plan: gathering, refining and what they add to gear).
- **Before starting work, find or open its issue.** Work that's part of a plan is a sub-issue of the tracking issue (`gh api -X POST repos/sotalore/sotalore/issues/<tracking>/sub_issues -F sub_issue_id=<issue id>`, where the id is `gh api repos/sotalore/sotalore/issues/<n> -q .id`).
- **PRs say "Closes #N"** for the issue they finish. When a step lands, tick it on the tracking issue and add a one-line comment linking the PR.
- **Labels:** `bug` or `enhancement`, and `tracking` for plans. Requests to a plugin are issues in that plugin's repo, answered there. Plans that span repos are tracked in `sotalore/hq`.
- **The repo is public, so issues are too.** Never put credentials, tokens or anything about users in one.
- `gh` is signed in as Darren, so end issues and comments you write with `_Opened by Claude Code for @darrenboyd._` (or "Comment by Claude Code") so it's clear who wrote them.
- `docs/solutions/` holds documented solutions to past problems (bugs, best practices, workflow patterns), organized by category with YAML frontmatter (`module`, `tags`, `problem_type`); it's relevant when implementing or debugging in an area it covers.
- After a solved, verified problem, offer once to invoke the `ce-compound` skill at the completion checkpoint only when the work produced durable project reasoning that is not readily recoverable from the final code, tests, types, comments, or existing documentation, and losing it would plausibly cause recurrence, material risk, or substantial rediscovery. Apply this counterfactual: if the learning document disappeared, would a future engineer reading the final implementation still be likely to repeat the mistake or redo substantial investigation? If not, do not offer. Completion, effort, and diff size alone are not enough. Offer at the checkpoint so a qualifying learning can ship in the PR that produced it, and only where the repository treats captured learnings as tracked, committed knowledge.
- Write every report, summary, or handoff to the user through the `ce-noslop` skill. This applies when you are the top-level agent writing to the user, not when you are a subagent reporting to its caller. Do not apply it to code, config, verbatim quotes, or text the user asked to post as written.
