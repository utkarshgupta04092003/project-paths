# 09. Load Test and Scaling Lab

Measure how much traffic a small service can take, add copies, and find what stops it growing. It helps a team plan capacity with evidence.

**Time:** about 18–26 hours

Before you start, you should know how to handle requests concurrently (several in progress together), run several servers, and calculate averages and percentiles.

## What to build

- An app copy works on at most 4 requests at once, each for 100 ms. Up to 8 more wait. Others get 503 immediately. Free a place before sending its reply.
- `GET /work` returns 200 with the copy's ID. Use waiting, not heavy calculation.
- A load balancer (a router that shares requests) picks the healthy copy with the fewest requests in progress. A 503 from a busy copy does not make it unhealthy, and is not retried.
- A separate store service works on 8 requests at once, each for 100 ms; the rest wait. `GET /stored-work` keeps its app place while calling the store.
- A load tool runs a chosen number of workers. Each sends its next request after a reply, waiting 100 ms first after a 503.
- Run for 35 seconds and ignore the first 5. Report successful requests per second, errors, each copy's share, and p95 time of successes (sort; take position `0.95 × n`, rounded up).

## Sample runs

Before running, predict each result. These ranges allow for overhead on an otherwise idle computer.

| Run: copies, workers | Successes per second | p95 ms |
| :--- | ---: | ---: |
| A: 1, 4 | 34–41 | 100–150 |
| B: 1, 8 | 34–41 | 200–280 |
| C: 1, 12 | 34–41 | 300–400 |
| D: 1, 20 | 34–41 | 250–400 |
| E: 2, 8 | 68–82 | 100–180 |
| F: 4, 16 | 136–164 | 100–180 |
| G: 4, 16, `/stored-work` | 68–82 | 200–300 |

Runs A–F use `/work`.

## Build and check

1. Start one copy. Send 20 requests at once: 12 return 200 and 8 return 503.
2. Add the balancer and load tool. Run A–D. Only D has 503 replies.
3. Run E and F with no errors. In E, each copy serves 40–60% of successes. Run F again and stop one copy halfway through. A few errors are allowed for 5 seconds, then none. Over the last 10 seconds, throughput is 95–122 per second.
4. Restore four copies, add the store and run G. It does not reach F's rate. Write a short report comparing predictions, results and the limiting part in each run.

## Hints

- Requests in progress equals requests per second times seconds each takes.
- Check that the load tool is not the slowest part. Reusing connections helps.
- If a result is outside its range, inspect each layer's waiting time.

## Extra challenge

Add automatic scaling: start or stop copies based on waiting requests, with a delay to prevent rapid flipping.
