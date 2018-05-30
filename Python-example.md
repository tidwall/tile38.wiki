[python_redis project page](https://github.com/andymccurdy/redis-py)

## Install

```
pip install redis
```

## Example

All Tile38 commands should be sent using the `client.execute_command(command)` function.

```python
import redis
def test_tile38():
    client = redis.Redis(host='127.0.0.1', port=9851)
    # insert data
    result = client.execute_command('SET', 'fleet', 'truck', 'POINT', 33.32, 115.423)
    # print result
    print result
    # get data
    print client.execute_command('GET', 'fleet', 'truck')

if __name__ == '__main__':
    test_tile38()
```

*Thanks to [@beyoung](https://github.com/beyoung) for providing this example code*