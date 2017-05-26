Getting started is quick and painless.

1. Add the `websocket-rails` gem to your Gemfile and run the `bundle` command.

2. Run the installation generator: `rails g websocket_rails:install`

3. Create a new [WebsocketRails Controller](WebsocketRails Controllers) and direct events to it using the [Event Router](https://github.com/DanKnox/websocket-rails/wiki/The-Event-Router).

4. Remove the Rack::Lock middleware by adding the following line to your `config/application.rb` file.

  ```ruby
  config.middleware.delete Rack::Lock
  ```

5. Start the web server: `rails server`

The generator will create a new event route file located at
`config/events.rb`. You can use this file to direct
incoming events to controller actions. More information on using the
event router is located in the [Event Router Wiki](https://github.com/DanKnox/websocket-rails/wiki/The-Event-Router). An initialization file will be created in `config/initializers/websocket_rails.rb` which can be used to configure WebsocketRails.

The generator will also require the JavaScript client in your `application.js` manifest file. The JavaScript client allows you to bind callback functions to events published from your Rails application and trigger new events back on the server.

## Non EventMachine Based Web Servers (Phusion Passenger Etc.)

If you are using a **non-eventmachine** based production web server such as Phusion Passenger, you will need to use the standalone server mode. Refer to the wiki [for more information](https://github.com/websocket-rails/websocket-rails/wiki/Standalone-Server-Mode).

### Upgrading From Prior Versions

If you are upgrading from an older version of the gem, check out the
[Configuration Wiki](https://github.com/DanKnox/websocket-rails/wiki/Configuration) to see the new options available.

### When you get error with socket connection

[This pull request](https://github.com/websocket-rails/websocket-rails/pull/430) would help you.  
Change gemfile as following
```ruby
gem 'websocket-rails', github: 'recurser/websocket-rails', branch: 'bugfix/388-latest-faye-websocket'
```