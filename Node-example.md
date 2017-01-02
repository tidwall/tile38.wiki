[node_redis project page](https://github.com/NodeRedis/node_redis)


##Install
Install the node_redis library:

```
npm install redis
```

##Example

All Tile38 commands should be sent using the `client.send_command(name, args, callback)` function.

```javascript
var redis = require("redis")
var client = redis.createClient(9851, "localhost")

client.send_command(
	"SET", ["fleet", "truck1", "POINT", "33", "-115"], 
	function(err, reply){
		if (err){
			// ERROR
		}else{
			console.log(reply)
			// OK
		}
	}
)

client.send_command(
	"GET", ["fleet", "truck1"],
	function(err, reply){
		if (err){
			// ERROR
		}else{
			console.log(reply)
			// {"type":"Point","coordinates":[-115,33]}
		}
	}
)

```