[go-redis project page](https://github.com/go-redis/redis)

## Install

```
go get gopkg.in/redis.v5
```

## Example

All Tile38 commands should  use  `redis.NewStringCmd(...args)` to orgnize parameters, then, use `Process()` to request result ,and get result by using `Result()`.

```go
import (
	redis "gopkg.in/redis.v5"
 	"log"
)
func main(){
	client := redis.NewClient(&redis.Options{
		Addr: "127.0.0.1:9851",
	})
	cmd := redis.NewStringCmd("SET", "fleet", "truck", "POINT", 33.32, 115.423)
	client.Process(cmd)
	v, _ := cmd.Result()
	log.Println(v)
	cmd1 := redis.NewStringCmd("GET", "fleet", "truck")
	client.Process(cmd1)
	v1, _ := cmd1.Result()
	log.Println(v1)
}
```

*Thanks to [@beyoung](https://github.com/beyoung) for providing this example code*
