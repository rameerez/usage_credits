# frozen_string_literal: true

source "https://rubygems.org"

# Runtime dependencies are specified in usage_credits.gemspec
gemspec

# Ecosystem development can test an unreleased wallets version without
# weakening the runtime gemspec constraint. CI/release builds omit this and
# resolve the published dependency normally.
if ENV["WALLETS_PATH"]
  gem "wallets", path: File.expand_path(ENV.fetch("WALLETS_PATH"), __dir__)
end

# Build & release tools
gem "rake", "~> 13.0"

group :development do
  gem "appraisal"
  gem "bundler-audit", "~> 0.9"
  gem "web-console"

  # Code quality
  gem "standard", ">= 1.35.1"
  gem "rubocop", "~> 1.0"
  gem "rubocop-minitest", "~> 0.35"
  gem "rubocop-performance", "~> 1.0"
end

group :test do
  gem "minitest", "~> 5.0"
  gem "mocha"
  gem "simplecov", require: false
  gem "vcr"
  gem "webmock"

  # Payment processors (for testing Pay integration)
  # Note: stripe version is specified in Appraisals per Pay version. Pay 12.3+
  # requires paddle ~> 3 (Ruby 3.3+); the appraisals for older Pay releases
  # override it to ~> 2.6.
  gem "braintree", ">= 2.92.0"
  gem "lemonsqueezy", "~> 1.0"
  gem "paddle", "~> 3.0"
  # braintree requires ostruct without declaring it, and Ruby 4.0 no longer
  # ships it as a default gem. paddle 2.x used to pull it in transitively.
  gem "ostruct"

  # Receipts
  gem "prawn"
  # Pay 11 requires receipts ~> 2; receipts 3.0.0 makes it raise at boot.
  gem "receipts", "~> 2"

  # Database adapters (for multi-database testing)
  gem "sqlite3", ">= 2.9.5"
  gem "pg"
  gem "mysql2"

  # Dummy Rails app
  gem "bootsnap", require: false
  gem "puma"
  gem "importmap-rails"
  gem "sprockets-rails"
  gem "stimulus-rails"
  gem "turbo-rails"

  # Fix RDoc version conflict (Ruby 3.4+ ships with 7.0.3)
  gem "rdoc", ">= 7.0"
end
