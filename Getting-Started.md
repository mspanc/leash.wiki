# Introduction

Leash relies on [devise](https://github.com/plataformatec/devise) for handling authentication. It means that if you want to add an `Admin` type to Leash, you should create such model first.

In this example we will handle `Admin` user class.

# Installation

Run the leash generator if you haven't done that yet:

    rails generate leash:install

# Generating user class

Run the devise generator if you haven't done that yet:

    rails generate devise:install

Generate the model:

    rails generate devise Admin

Customize generated migrations and model and then run migrations:

    rake db:migrate

Then add this class to `config/initializers/leash_server.rb`:

    Leash.configure do |config|
      config.user_classes = [ "Admin" ]
    end

TBC