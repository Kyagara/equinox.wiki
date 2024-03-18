Rate limiting is enabled by default in a default equinox client. For now the only `store` available is internal, though I want to add Redis support in the future, maybe using a lua script.

Rate limiting can be disabled by passing `nil` when building a client, this can be useful if you have equinox passing through a proxy that handles it for you. 

> [!CAUTION]
> When disabling rate limit, test and make sure everything is working as intended, this is a crucial system to prevent abusing the Riot API.

More information on rate limiting for the Riot API:

- [Hextechdocs](https://hextechdocs.dev/rate-limiting/)
- [Riot developer portal](https://developer.riotgames.com/docs/portal#web-apis_rate-limiting)

## RateLimit

You can create an `InternalRateLimit` with `NewInternalRateLimit(limitUsageFactor, intervalOverhead)`.

```go
rateLimit := ratelimit.NewInternalRateLimit(0.99, time.Second)

type RateLimit struct {
	Route   map[string]*Limits
	Enabled bool
	// Factor to be applied to the limit. E.g. if set to 0.5, the limit will be reduced by 50%.
	LimitUsageFactor float64
	// Delay in milliseconds to be added to reset intervals.
	IntervalOverhead time.Duration
	mutex            sync.Mutex
}
```

### Reserve

After creating a request and checking the cache, the client will `Reserve()` a token, initializing the `Application` and `Method` buckets in a **route** AND the **MethodID** if not initialized.

If rate limited, `Reserve()` will block until the next bucket reset. The `context` from the endpoint method will be passed, allowing for the blocking to be cancelled.

Checks will be done to see if waiting would exceed the deadline set in the context, returning an error if it would.

`Reserve()` will then reserve one token for the `Application` in a **route** and the ``Method`` in that **route**.

### Update

After receiving a response, `Update()` will verify that the current buckets in memory match the ones received by the Riot API, if they don't, it will force an update in all buckets.

> By 'matching', I mean that the current **baseLimit** and **interval** in the buckets already in memory match the ones received by the Riot API.

## Bucket

A `Limit` for the Application or Method is a `Bucket`:

```go
type Bucket struct {
	// Next reset
	next time.Time
	// Current number of tokens, starts at limit
	tokens int
	// The limit given in the header without any modifications
	baseLimit int
	// Maximum number of tokens
	limit int
	// Time interval in seconds
	interval         time.Duration
	intervalOverhead time.Duration
	mutex            sync.Mutex
}
```

When creating a bucket, `interval` is the time in seconds between resets, `limit` is the maximum number of tokens taking into account the `LimitUsageFactor` from the `RateLimit`, and `tokens` is the current number of tokens.

```go
func NewBucket(interval time.Duration, intervalOverhead time.Duration, baseLimit int, limit int, tokens int) *Bucket {
	return &Bucket{
		interval:         interval,
		intervalOverhead: intervalOverhead,
		baseLimit:        baseLimit,
		limit:            limit,
		tokens:           tokens,
		next:             time.Now().Add(interval + intervalOverhead),
		mutex:            sync.Mutex{},
	}
}
```

In sort:

- When a bucket is **full**, the amount of tokens will be the same as the `limit` field - Rate limited, not able to `Reserve()` a request from the bucket.
- When a bucket is **empty**, the amount of tokens will be 0 - Not rate limited, able to `Reserve()` a request.

When initializing a bucket, the current amount of tokens will be the same as the count provided from the `X-App-Rate-Limit-Count` and `X-Method-Rate-Limit-Count` headers.

```go
func (r *RateLimit) parseHeaders(limitHeader string, countHeader string, limitType string) *Limit {
	if limitHeader == "" || countHeader == "" {
		return NewLimit(limitType)
	}

	limits := strings.Split(limitHeader, ",")
	counts := strings.Split(countHeader, ",")

	if len(limits) == 0 {
		return NewLimit(limitType)
	}

	limit := &Limit{
		buckets:    make([]*Bucket, len(limits)),
		limitType:  limitType,
		retryAfter: 0,
		mutex:      sync.Mutex{},
	}

	for i, limitString := range limits {
		baseLimit, interval := getNumbersFromPair(limitString)
		newLimit := int(math.Max(1, float64(baseLimit)*r.LimitUsageFactor))
		count, _ := getNumbersFromPair(counts[i])
		limit.buckets[i] = NewBucket(interval, r.IntervalOverhead, baseLimit, newLimit, count)
	}

	return limit
}
```