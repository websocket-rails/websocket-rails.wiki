WebsocketRails supports synchronization between multiple load balanced server instances and the ability to trigger channel events from within background jobs. In development mode, synchronization allows developers to trigger events directly from the Rails console.

The synchronization is accomplished using Redis to propagate messages out to all active servers. __You will need a Redis server running to use this feature.__

## Enabling Synchronization

To utilize synchronization, you will need to enable it in your initializer file. You can find this option in your `config/initializers/websocket_rails.rb` initializer

```ruby
WebsocketRails.setup do |config|
  config.synchronize = true
end
```
This is a required configuration in order to have Sidekiq process jobs in a multi-threaded environment 

By default, WebsocketRails will attempt to connect to Redis on localhost:6379. If you need to change this, you can set your redis host and port explicitly.

```ruby
WebsocketRails.setup do |config|
  config.synchronize = true
  config.redis_options = {:host => 'redis-host', :port => '1234'}
end
```

## That's It

Once synchronization has been enabled, events will automatically propagate to all active server instances. You can trigger channel events from background jobs just like you would anywhere else in your application.

```ruby
WebsocketRails[:channel_name].trigger :event_name, data_object
```