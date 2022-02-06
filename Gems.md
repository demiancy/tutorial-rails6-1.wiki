# Gems 

### Mysql2
Add support to mysql database  

**Install**  

    gem install mysql2

### Devise
Add support to authentication users

**Install**  

    gem install devise

Run the generator  

    rails generate devise:install  

Add the config in the environment  

    config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }

Add the root path in routes file  

    root to: "home#index"

Add the flash messages in the layout file (application.html.erb) 

    <p class="notice"><%= notice %></p>
    <p class="alert"><%= alert %></p>

Copy the device view into the project for customization (optional)   

    rails g devise:views

Add the user model

    rails g device User

### Nested Scaffold
A scaffold command that generates a set of perfectly working nested resource

**Install**  

    gem install nested_scaffold

**Use**

    rails g scaffold Model attributes

### Stimulus Reflex
A new way to craft modern, reactive web interfaces with Ruby on Rails.

**Install**  

    bundle add stimulus_reflex

Run the generator  

    bundle exec rails stimulus_reflex:install

### Pry-rails
For debugging. 

**Install**  

    add gem 'pry-rails', :group => :development to Gemfile
