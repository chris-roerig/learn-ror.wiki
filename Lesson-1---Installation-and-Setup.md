
# Learn Ruby On Rails

## Lesson 1 - Installation and Setup

Objectives
* Install Ruby via RVM
* Generate a new Rails application
* Add test suite gems to the Gemfile
* Install Rspec
* Configure Database Cleaner
* Introduce Factory Bot
* Version Control

### Ruby via RVM

Ruby must be installed before you can run Ruby on Rails. RVM (Ruby Version Manager) allows for easy installation and management of multiple versions of Ruby. For more information [visit the RVM homepage](https://rvm.io/rvm/install).

Install RVM, the most stable version of Ruby, and the latest Ruby on Rails

```
\curl -sSL https://get.rvm.io | bash -s stable --rails
```

### Generating a New Application

It is very easy to generate a new application once you have Ruby and the Ruby on Rails gem installed.

```
rails new my_app
```

A couple flags to be aware of are `-T` and `--api`

* `-T` will skip setting up a test enironment (minitest by default). This is handy if you plan on using a different testing suite such as Rspec.`rails new my_app -T`

* `--api` will tell Rails to generate an API only application, meaning it only load components required to build HTTP APIs and skip loading and generating other components such as views and assets. `rails new my_app --api`

To learn about Rails options run

```
rails new --help
```

### Configuration

Before diving right into the code, it's smart to populate the Gemfile with core gems that will support the app.

***What are "gems"?***  A Ruby gem is a packaged software library managed by the RubyGem package manager. Gems make it easy to manage, share and include code libraries.

Now is a good time to include a testing suite gem if the application was generated without Minitest. Here is an example of using [Rspec](https://github.com/rspec/rspec-rails) along with [FactoryBot (Rails)](https://github.com/thoughtbot/factory_bot_rails)
and [DatabaseCleaner](https://github.com/DatabaseCleaner/database_cleaner). Note both gems are loaded under the "test" group. Groups are the environments that the specified gems will be loaded in. A gem will always be loaded (in all environments) if it's specified outside of a group.

```
group :test do
  gem "rspec-rails"
  gem "database_cleaner"
  gem "factory_bot_rails"
end
```

Next, install the newly added gems by running

```
bundle install
```

#### Setup Rspec

Now that the Rspec gem has been downloaded, its time to install and configure it into the new application. Many Rails gems include their own generators and tools that make working with it easier.

Run the following to install rspec
```
rails generate rspec:install
```

The output should look very similar to the following:
```
Running via Spring preloader in process 41567
      create  .rspec
      create  spec
      create  spec/spec_helper.rb
      create  spec/rails_helper.rb
```
Lets break down what these files are.

* **.rspec** - This file contains output (format, color, etc) configuration of rspec. [Read more about it here](https://github.com/rspec/rspec/wiki#configure-rspec)
  ```
  # example .rspec file
  --color
  --format documentation
  --profile
  --backtrace
  ```
* **spec/** - This directory is where the application's tests are stored. 
* **spec/spec_helper.rb** - For configuring specs that don't depend on Rails (such as specs for classes in the lib directory)
* **spec/rails_helper.rb** - For specs which do depend on Rails. This is is the file you will typically be editing. 

Finally, let's setup Rails to automatically create tests for us when we generate models.

Edit `config/application.rb`

Replace this:

```
# Don't generate system test files.
config.generators.system_tests = nil
```

With this:

```
config.generators do |g|
    g.test_framework :rspec, fixture: false, view_specs: false,
                      controller_specs: false, helper_specs: false,
                      routing_specs: false,
                      fixture_replacement: "factory_bot"
end
```

*Knowing whether to configure spec_helper.rb or rails_helper.rb can be a bit confusing. It's important to know that rails_helper.rb will require spec_helper so there is no need to require spec_helper.rb.*

View the [Rspec documentation](https://github.com/rspec/rspec-rails) for more information. 

#### Configure Database Cleaner

> Database Cleaner is a set of strategies for cleaning your database in Ruby.
>
>The original use case was to ensure a clean state during tests. Each strategy is a small amount of code but is code that is usually needed in any ruby app that is testing with a database.

Getting started with Database Cleaner is not the easiest task. The code below is a good generic configuration that can be customized if something more advanced is needed.

Copy to the following to `spec/rails_helper.rb`

```
config.use_transactional_fixtures = false

# Use transactions by default
config.before :each do
  DatabaseCleaner.strategy = :transaction
end

# For the javascript-enabled tests, switch to truncation, but *only on tables that were used*
config.before :each, :js => true do
  DatabaseCleaner.strategy = :truncation, {:pre_count => true}
end

config.before :each do
  DatabaseCleaner.start
end

config.after :each do
  DatabaseCleaner.clean
end
```
[Usage example](https://gist.github.com/chris-roerig/bd5853d1e358457c10bf0af265529cdf)

#### Factory Bot?

> Factory Bot is a library for setting up Ruby objects as test data.

Factories are stored in `spec/factories` and will be generated automatically when using Rails generators that create Models.

View the [Factory Bot README](https://github.com/thoughtbot/factory_bot_rails) for information.

### Get It Under (Version) Control

Before going any further, it's best to check the project into a version control system. Git is easy to use and is initialized automatically by the `rails new` command. 

Since the repository is already initialized, the next step is to add the files that should be checked in. Using a `.` will tell Git to add "all" files. **Note**, when a new Rails application is generated a hidden file called .gitignore is created. The .gitignore file excludes files such as logs, databases and temp files.

From the root of the project run
```
git add .
```

Next, commit the files. Typically a commit message should be short and descriptive information regarding what has changed. In this case, the traditional message is usually "initial commit" or "first commit".

```
git commit -m "first commit"
```

It's possible to revert the project back to this state in the future now that the code has been committed. 

[Click here to learn more about using Git](https://services.github.com/on-demand/resources/cheatsheets/)