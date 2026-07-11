# Concurrent HTTP load testing in Go: the worker-pool pattern

A load tester is a great way to learn Go concurrency in earnest: a fixed pool of workers, a shared
client, context cancellation, and a clean latency summary.

## Fixed worker pool (constant concurrency)

Spawn `concurrency` goroutines that pull work until a shared counter is exhausted — not one goroutine
per request.

```go
var remaining int64 = int64(totalRequests)
var wg sync.WaitGroup
var mu sync.Mutex
results := make([]Result, 0, totalRequests)

for i := 0; i < concurrency; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        for {
            if atomic.AddInt64(&remaining, -1) < 0 {
                return
            }
            select {
            case <-ctx.Done():
                return
            default:
            }
            res := doRequest(ctx, client, url)
            mu.Lock()
            results = append(results, res)
            mu.Unlock()
        }
    }()
}
wg.Wait()
```

`atomic.AddInt64` hands each worker a unique "ticket"; when the counter goes negative the worker
stops — exactly `totalRequests` requests, with no lock on the decision path.

## Reuse connections

A fresh client per request kills keep-alive. Share one client, and raise the idle-connection limit or
high concurrency won't actually reuse sockets:

```go
tr := http.DefaultTransport.(*http.Transport).Clone()
tr.MaxIdleConnsPerHost = concurrency * 2
client := &http.Client{Timeout: timeout, Transport: tr}
```

## Graceful cancellation

Wire `SIGINT` to a context so Ctrl-C stops in-flight work and still prints a report:

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)
defer stop()
```

## Percentiles (nearest-rank)

```go
func percentile(sorted []time.Duration, p int) time.Duration {
    if p <= 0 {
        return sorted[0]
    }
    if p >= 100 {
        return sorted[len(sorted)-1]
    }
    rank := int(math.Ceil(float64(p)/100*float64(len(sorted)))) - 1
    return sorted[rank]
}
```

## Test it with `httptest` and `-race`

```go
srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
    w.WriteHeader(http.StatusOK)
}))
defer srv.Close()
// run the load test against srv.URL, then assert on the counts
```

Always run `go test -race ./...` on concurrent code — it catches the data race you didn't see (a
missing lock on the results slice, for instance).
