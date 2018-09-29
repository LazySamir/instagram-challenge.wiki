
group :development, :test do
  gem 'rspec-rails', '~> 3.8'
end

rails generate rspec:install
+ .rspec
+ spec/spec_helper
+ spec/rails_helper

Once installed, rails generate model/controller will create spec files instead of Test::Unit

Independently: can run `rails generate rspec:MODEL`