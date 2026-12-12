source 'https://rubygems.org'
ruby '4.0.10'

gem 'actionmailer-text'
gem 'active_storage_validations'
gem 'addressable'
gem 'authlogic'
gem 'aws-sdk-s3'
gem 'browser'
gem 'browserslist_useragent'
gem 'cgi', '~>0.3.6'
gem 'connection_pool' # for dalli > 3
gem 'csv'
gem 'dalli'
gem 'elasticsearch', '~> 7.x'
gem 'elasticsearch-model', '~> 7.x'
gem 'elasticsearch-rails', '~> 7.x'
gem 'faraday'
gem 'faraday-follow_redirects'
gem 'faraday-typhoeus'
gem 'formtastic'
gem 'friendly_id'
gem 'geokit'
gem 'geokit-rails'
gem 'gibbon' # mailchimp connect
gem 'htmlentities'
gem 'image_processing'
gem 'jsonapi-rails'
gem 'listen'
gem 'lograge'
gem 'mime-types'
gem 'mojo_magick'
gem 'mysql2'
gem 'nokogiri'
gem 'opensearch-ruby'
gem 'openssl', '~> 3.x'
gem 'postmark'
gem 'postmark-rails'
gem 'puma'
gem 'qr4r'
gem 'racc'
gem 'rack-cors', require: 'rack/cors'
gem 'rails', '~> 8.0.x', require: false
gem 'rails-observers'
gem 'rdiscount' # markdown processor
gem 'recaptcha', require: 'recaptcha/rails'
gem 'responders'
gem 'ruby-vips'
gem 'scrypt'
gem 'slim-rails'
gem 'typhoeus'
# gem 'unicorn' # webserver
gem 'vite_rails'

group :test do
  # gem 'capybara'
  # Fix for https://github.com/teamcapybara/capybara/issues/2865
  gem 'capybara', git: 'https://github.com/teamcapybara/capybara', branch: 'master'
  gem 'capybara-email'
  gem 'capybara-screenshot'
  gem 'capybara-select-2', git: 'https://github.com/rcode5/capybara_select2', branch: 'chore/fix-tag-selector-for-select2-4.2.0'
  gem 'cucumber'
  gem 'cucumber-rails', require: false
  gem 'launchy' # Required to dump the page when running cucumber features
  gem 'rspec_junit_formatter'
  gem 'selenium-webdriver'
  gem 'vcr'
  gem 'webmock'
end

group :development do
  gem 'awesome_print'
  gem 'better_errors'
  gem 'binding_of_caller'
  gem 'capistrano', require: false
  gem 'capistrano3-puma',   require: false
  gem 'capistrano-bundler', require: false
  gem 'capistrano-local-precompile', github: 'rcode5/capistrano-local-precompile', require: false, branch: 'master'
  gem 'capistrano-rails', require: false
  gem 'capistrano-rbenv', require: false
  gem 'debug'
  gem 'letter_opener'
  gem 'rails_best_practices'
  gem 'scout_apm'
  # gem 'unicorn-rails'
end

group :test, :development do
  gem 'bundle-audit'
  gem 'byebug'
  gem 'database_cleaner'
  gem 'dotenv-rails'
  gem 'elasticsearch-extensions', require: false
  gem 'factory_bot', require: false
  gem 'factory_bot_rails', require: false
  gem 'faker'
  gem 'opensearch-extensions', require: false, path: './local_gems/opensearch-extensions'
  gem 'rails-controller-testing'
  gem 'rspec-collection_matchers'
  gem 'rspec-its'
  gem 'rspec-rails'
  gem 'rubocop', '1.84.2', require: false
  gem 'rubocop-performance', require: false
  gem 'rubocop-rails', require: false
  gem 'ruby_audit'
  gem 'shoulda-matchers'
  gem 'simplecov'
  gem 'test-prof'
end

# gem "derailed", "~> 0.1.0"
# gem "stackprof", "~> 0.2.15"
# gem "derailed_benchmarks", "~> 1.7"
