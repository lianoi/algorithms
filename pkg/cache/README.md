# Thread-Safe Prompt Cache (LRU with Eviction)

## Context

To save API costs and reduce latency, the AI platform caches the responses to common prompts. However, memory is limited, and the cache must automatically evict the oldest, least-used data when it gets full.

## Task 

Implement a concurrent-safe Least Recently Used (LRU) Cache.

## Requirements

1. Implement `Get(key string) (string, bool)` and `Put(key string, value string)`.
2. When `Put` causes the cache to exceed its `capacity`, evict the least recently used item.
3. Any `Get` or `Put` operation on a key updates its status to be the most recently used.
4. All operations must execute in `O(1)` time complexity.
5. Must handle highly concurrent read/write access (consider `sync.RWMutex`).
