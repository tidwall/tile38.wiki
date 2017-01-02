## Ruby example for Tile38

[redis-rb project page](https://github.com/redis/redis-rb)

To install redis-rb, run the following command:
```
gem install redis
```
Or if you are using bundler, add
```
gem 'redis', '~>3.2'
```
to your `Gemfile`, and run `bundle install`

Complete example:

Since tile38 is using the redis commands but not the redis semantics it is advised to use the generic `call` method to send commands to the tile38 server.

```ruby    
require 'redis'
    
redis = Redis.new(host: 'localhost', port: 9851)
    
redis.call(:set, 'fleet', 'truck1', 'POINT', '33', '-115')
# => 'OK'
    
redis.call(:get, 'fleet', 'truck1')
# => '{"type":"Point","coordinates":[-115,33]}'
```