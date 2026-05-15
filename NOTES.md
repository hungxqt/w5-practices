## Step 0 - Confirm the app works in its current "non-serverless" form

Test API POST request from local environment:

![alt text](images/image.png)

## Step 1 - Pick your strategy

### Latency Comparison

#### Option A — api-proxy (chosen)

```
API Gateway → Lambda runtime → ginLambda.ProxyWithContext()
  → in-memory request conversion → gin.Engine.ServeHTTP()
```

Everything runs in-process. The API Gateway event is mapped directly into an
`http.Request` and passed to Gin — no HTTP serialization, no networking, no
extra processes.

- Lowest operational overhead
- Fast cold starts
- Minimal latency

#### Option B — Lambda Web Adapter

```
API Gateway → Lambda runtime → Web Adapter
  → localhost HTTP → Gin server → response
```

The adapter starts a separate HTTP server and forwards requests over localhost.

Extra overhead:
- ~2–5 ms per request (localhost round-trip)
- Higher cold starts from adapter startup, HTTP server boot, and port readiness checks

More moving parts for no real benefit in this case.

#### Option C — Plain `aws-lambda-go`

```
API Gateway → Lambda runtime → custom handler
```

Latency is similar to Option A, but all routing and request handling must be
written manually. You lose (or must reimplement): Gin middleware, route params,
JSON binding, and response helpers.

### Code Impact

| Option            | Changes                                    |
| ----------------- | ------------------------------------------ |
| A) api-proxy      | ~24 lines in `main.go`                     |
| B) Web Adapter    | Layer config, scripts, template changes    |
| C) Plain handler  | ~40–50 lines of manual handler code        |

### Choose A because

1. No existing files need modification.
2. Gin works unchanged inside Lambda.
3. Better cold-start performance than Web Adapter.
4. Single binary deployment — no extra layers or proxy processes.

**In short:** Option A gives the simplicity and latency of a native Lambda
handler while keeping the full Gin framework intact.

## Step 2 — Implement

## Step 3 — Build + deploy

![alt text](images/image_1.png)

![alt text](images/image_2.png)

![alt text](images/image_3.png)

## Step 4 - Smoke-test the live URL

![alt text](images/image_4.png)

We have the same response with the local environment

## Step 5 - Measure cold start

![alt text](images/image_5.png)

We can see that, the cold start time is 85.69ms

## Step 6 - Teardown

![alt text](images/image_6.png)

## Evidence pack

![alt text](images/image_7.png)