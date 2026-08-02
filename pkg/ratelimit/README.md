# Rate Limit

## The AI Gateway Rate Limiter (Token Bucket)

### Context

Generative AI endpoints (like Chat Completions) are extremely resource-intensive. If one tenant on the multi-tenant AI platform sends a spike of requests, it can crash the GPU nodes and cause starvation for other tenants.

### Goal

Implement a thread-safe Token Bucket rate limiter to protect the LLM API.

### Requirements

Define a RateLimiter struct that allows a maximum of capacity tokens.

The bucket should refill at a rate of refillRate tokens per second.

Implement an AllowRequest(tenantID string, tokens int) bool method. If the bucket has enough tokens, deduct them and return true. If not, return false.

The solution must be thread-safe, as thousands of concurrent API requests will hit this method simultaneously.

### Starter Interface

```Go
type RateLimiter interface {
    AllowRequest(tenantID string, tokens int) bool
}

func NewTokenBucketLimiter(capacity int, refillRatePerSec int) RateLimiter {
    // Your implementation
}
```