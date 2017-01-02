[redic project page](https://github.com/amakawa/redic)

## Install
You can install it using rubygems.

```
gem install redic
```

## Example

Since tile38 is using the redis commands but not the redis semantics it is advised to use the generic `call` method to send commands to the tile38 server.

```ruby    
require 'redic'

r = Redic.new 'redis://127.0.0.1:9851'

r.call 'set', 'fleet', 'truck', 'point', '33', '-115'
# => 'OK'

r.call 'get', 'fleet', 'truck'
# => '{"type":"Point","coordinates":[-115,33]}'
```