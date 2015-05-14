# Introduction

## Overall architecture

You need to build 3 components to make leash working:

* Provider - an app that handles all authentication in a centralized manner.
* Strategy - a "plugin" for [omniauth](https://github.com/intridea/omniauth) - an de-facto standard authententication system for Rails apps that rely on OAuth2.
* Client - an app that uses Provider to handle its user accounts.

# Provider

Let's configure the provider first. Provider is an app that handles all authentication in a centralized manner.

## Installation

Create a fresh Rails app (if you don't have existing one):

    rails new MyProvider
    cd MyProvider

Run the leash generator if you haven't done that yet:

    rails generate leash:install

## Generating user class

Run the devise generator if you haven't done that yet:

    rails generate devise:install

Generate the underlying devise model:

    rails generate devise Admin

Customize generated migrations and model and then run migrations:

    rake db:migrate

Then add this class to `config/initializers/leash_server.rb`:

``` ruby
Leash.configure do |config|
  config.user_classes = [ "Admin" ]
end
```

# Strategy

Technically speaking, strategy is a separate project. It is a gem that can be published via rubygems or distributed in another way. 
 
## Boostrap

Create new directory for the project:

    mkdir omniauth-myapp
    cd omniauth-myapp

In this section all path names will be relative to this newly created directory.

Obviously please replace `MyApp` and `my_app` with your application name.

### Gem specification

Now we are going to create gem specification. Open `omniauth-my_app.gemspec` and paste the following code:

``` ruby
$:.push File.expand_path("../lib", __FILE__)

require "omniauth-my_app/version"

Gem::Specification.new do |s|
  s.name        = "omniauth-my_app"
  s.version     = OmniAuth::MyApp::VERSION
  s.authors     = ["John Whatever"]
  s.email       = ["john@example.com"]
  s.homepage    = "http://github.com/my_app/omniauth-my_app"
  s.summary     = "Official OmniAuth strategy for MyApp apps"
  s.description = "Official OmniAuth strategy for MyApp apps"

  s.add_dependency 'omniauth', '~> 1.0'
  s.add_dependency 'omniauth-oauth2', '~> 1.1'

  s.files         = `git ls-files`.split("\n")
  s.require_paths = ['lib']
  s.required_ruby_version = '>= 1.9.3'
end
```

### Main gem file

Create `lib/omniauth-my_app.rb` with the following content:

``` ruby
require "omniauth-my_app/version"
require "omniauth"

module OmniAuth
  module Strategies
    autoload :MyApp 'omniauth/strategies/my_app'
  end
end

OmniAuth.config.add_camelization 'my_app', 'MyApp'
```

### Version

Create `lib/omniauth-my_app/version.rb` with the following content:

``` ruby
module OmniAuth
  module MyApp
    VERSION = "1.0.0"
  end
end
```

### Strategy itself

Create `lib/omniauth-my_app/omniauth/strategies/my_app.rb` with the following content:

``` ruby
require 'omniauth/strategies/oauth2'

module OmniAuth
  module Strategies
    class MyApp < OmniAuth::Strategies::OAuth2
      option :name, 'my_app'

      option :client_options, {
        :site          => 'https://auth.myapp.net/',
        :token_url     => 'https://auth.myapp.net/oauth/token',
        :authorize_url => 'https://auth.myapp.net/oauth/authorize',
      }

      uid { raw_info["id"] }

      info do
        {
          email: raw_info["email"]
        }
      end

      def raw_info
        @raw_info ||= access_token.get('/oauth/user_info.json').parsed
      end
    end
  end
end
```

Replace `https://auth.myapp.net/` with your application base URL.


TBC