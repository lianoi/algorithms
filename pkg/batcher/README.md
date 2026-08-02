# LLM Dynamic Request Batcher (Concurrency & Channels)

## Context

Processing LLM inference requests one by one is highly inefficient for a GPU. Modern engines (like vLLM) wait a fraction of a second to collect multiple incoming requests into a "batch" before sending them to the GPU.

## Goal

Write a dynamic batching mechanism using Goroutines and Channels.

## Requirements:

You have an input channel incomingRequests <-chan Request.

You need to group these into slices ([]Request) and send them to a processBatch([]Request) function.

Batching Rules: A batch should be dispatched to the processing function either when it reaches MaxBatchSize (e.g., 8 requests) OR when MaxWaitTime (e.g., 50 milliseconds) has passed since the first item in the current batch arrived—whichever happens first.

Ensure there are no memory leaks or deadlocks when the input channel is closed.

## Starter Interface

```Go
type Request struct {
    Prompt string
    // other fields
}

func StartDynamicBatcher(incomingRequests <-chan Request, maxBatchSize int, maxWaitTime time.Duration, processBatch func([]Request)) {
    // Your implementation using select, channels, and time.Ticker/Timer
}
```