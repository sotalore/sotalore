source 'https://rubygems.org', cooldown: 7

ruby "4.0.10"

gem "ostruct" # silence deprecation warning

gem 'rails', '~> 8.1.0'
gem 'propshaft'
gem 'pg'
gem 'puma', '>= 6.0'

gem 'json', '< 3'

gem "importmap-rails", "~> 2.2"
gem "tailwindcss-rails"

gem 'turbo-rails'
gem 'stimulus-rails'

# Use Redis adapter to run Action Cable in production
gem 'redis', '~> 5.0', group: :development
# Use ActiveModel has_secure_password
gem 'bcrypt'

gem "image_processing", ">= 1.2"
gem "ruby-vips" # , "~> 2.0"
gem "aws-sdk-s3", require: false

gem 'lograge'
gem 'logtail-rails'

gem 'bootsnap'

gem "phlex-rails"
gem "phlex"
# refract 1.1.0 (used by phlex) still references Prism::MissingNode, which prism 2 removed.
gem "prism", "< 2"

gem 'kaminari'
gem 'local_time'
gem 'active_link_to'
gem 'redcarpet'

gem 'omniauth-discord'
gem 'omniauth-rails_csrf_protection'
gem 'pg_search'
gem 'pundit'
gem 'faraday'

gem "honeybadger"

gem 'icalendar'


group :production do
  gem 'cloudflare-rails'
end

group :test do
  gem "capybara"
  gem 'simplecov', require: false
end

group :development, :test do
  gem 'rspec-rails'
  gem 'factory_bot_rails'
  gem 'brakeman', require: false

  # Checks gems for known security problems (config/bundler-audit.yml lists any to ignore)
  gem 'bundler-audit', require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :development do
  gem 'guard-rspec', require: false
  gem 'hotwire-spark'
  gem 'listen'
  gem 'guard'
  gem 'libnotify'
end
