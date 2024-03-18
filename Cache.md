The cache package provides an interface to interact with different cache `stores`, like BigCache and Redis.

Cache is optional, you can pass `nil` when building the equinox client to disable caching. The default client has cache enabled using BigCache.

You can interact with the cache from the equinox client:

```go
client, err := equinox.NewClient("RIOT_API_KEY")
// Methods available: Get, Set, Delete and Clear.
body, err := client.Cache.Get("https://euw1.api.riotgames.com/...") // []byte, error
```

## Stores

- [BigCache](https://github.com/allegro/bigcache) - Internal cache
- [Redis](https://github.com/redis/go-redis) - Redis cache

## Examples

### BigCache

```go
ctx := context.Background()
cacheConfig := bigcache.DefaultConfig(4 * time.Minute)
cache, err := cache.NewBigCache(ctx, cacheConfig)
```

### Redis

```go
ctx := context.Background()
config := &redis.Options{
	Network: "tcp",
	Addr:    "127.0.0.1",
}
cache, err := cache.NewRedis(ctx, config, 4*time.Minute)
```