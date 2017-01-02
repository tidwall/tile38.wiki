[redic project page](https://github.com/amakawa/redic)

## Install

```
gem install redic
```

## Example

```ruby    
require 'redic'

r = Redic.new 'redis://127.0.0.1:9851'

r.call 'set', 'fleet', 'truck', 'point', '33', '-115'
# => 'OK'

r.call 'get', 'fleet', 'truck'
# => '{"type":"Point","coordinates":[-115,33]}'
```

*Thanks to [Jonatan Reiners](https://github.com/enc) for providing this example code*