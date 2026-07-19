# System design decision map

This is a coverage map, not a reading checklist.
Use it to notice missing mental models and choose practice that exposes them.
Do not read every linked topic in sequence.

A topic becomes **usable** only when you can explain its trigger and tradeoff from memory and apply it in two different systems.

## Stage 1: delivery and complete request paths

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Requirements and scope | Which three requirements will materially change this design? | Bitly, Pastebin |
| Back-of-the-envelope estimates | Which estimate would change storage, bandwidth, or partitioning? | Bitly, Video Streaming |
| Latency, throughput, and availability targets | Which target is user-visible and which component must satisfy it? | Chat, Payments |
| Core entities and interfaces | What state crosses the system boundary and what contract moves it? | Dropbox, Payments |
| API and transport choice | Which interaction needs request-response, streaming, or asynchronous delivery? | Chat, Notifications |
| Read and write paths | Can I trace every important arrow and state change? | Yelp, Chat |
| Decision tradeoffs | What requirement, benefit, cost, and revisit condition support this choice? | Every prompt |
| Time management and summary | Can I show a complete system by minute 25 and summarize it in three minutes? | Every retry and mock |

## Stage 2: data and access paths

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Relational versus non-relational storage | Which access pattern or guarantee drives the choice? | Ticketing, Social Graph |
| Data modeling and indexes | Which query must be cheap and what does the index cost on writes? | Yelp, Search Autocomplete |
| Replication | What failure is covered and how stale may reads become? | File Storage, Chat |
| Partitioning | What key spreads load without breaking the important query? | Metrics, Web Crawler |
| Hot keys and skew | Which entity can receive disproportionate traffic? | News Feed, Ticketing |
| Blob and metadata separation | Which data belongs in object storage and which belongs in an indexed store? | Dropbox, Video Streaming |

## Stage 3: performance and traffic control

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Cache placement | Which expensive path is repeated enough to cache? | Yelp, Distributed Cache |
| Cache policy and invalidation | Who owns freshness and what happens on a miss or stale read? | Price Tracker, News Feed |
| Naming, routing, and load balancing | How is a destination found, what is being balanced, and how are unhealthy targets removed? | API Gateway, Chat |
| Rate limiting and quotas | What identity, window, and consistency does the limit require? | Rate Limiter, API Gateway |
| CDN and edge delivery | Which content can move closer to users and how is it invalidated? | Video Streaming, File Storage |
| Backpressure | What happens when producers are faster than consumers? | Logging Pipeline, Metrics |

## Stage 4: asynchronous and real-time systems

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Queue and stream selection | Is work being distributed or is an ordered history being retained? | Notifications, Metrics |
| Delivery semantics | Where can duplicates or loss occur and how is the operation made safe? | Payments, Job Scheduler |
| Ordering | Which events need a shared order and at what scope? | Chat, Collaborative Editor |
| Long-lived connections | Where does connection state live and how does reconnection work? | Chat, Live Comments |
| Fan-out | Should work happen when data is written, read, or both? | Instagram Feed, News Feed |
| Scheduling and retries | Who owns leases, timeouts, retry policy, and dead work? | Job Scheduler, Web Crawler |

## Stage 5: correctness and resilience

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Consistency and isolation | Which concurrent outcomes are unacceptable? | Ticketing, Auction |
| Idempotency | What happens if the same request or event is processed twice? | Payments, Notifications |
| Contention and allocation | How is a scarce item reserved without overselling? | Ticketing, Ride Hailing |
| Failure detection and recovery | How is failure noticed and what state is needed to resume? | File Storage, Job Scheduler |
| Multi-region tradeoffs | Which operations can tolerate latency, staleness, or regional unavailability? | Chat, Feature Flags |
| Availability targets and error budgets | Which failures count against the promise and how much disruption is acceptable? | Payments, Video Streaming |
| Data durability and disaster recovery | What can be lost and how quickly must service recover? | File Storage, Payments |

## Stage 6: operability and trust

| Decision-sized skill | Retrieval check | Practice prompts |
| --- | --- | --- |
| Observability | Which signals reveal incorrect behavior before users report it? | Metrics, Logging Pipeline |
| Security boundaries | Where are identity, authorization, secrets, and abuse controls enforced? | File Storage, API Gateway |
| Privacy and deletion | Where does user data propagate and how is deletion completed? | Chat, Social Graph |
| Capacity and cost | Which component dominates cost at ten times the load? | Video Streaming, Metrics |
| Safe evolution | How can schemas, APIs, and consumers change independently? | Notifications, Feature Flags |

## How to use the map

1. Let an attempt expose the gap.
2. Find the smallest matching row.
3. Run a `foundation` session if the mental model is new; otherwise repair it after the attempt.
4. Create one compact concept note using `concepts/_template.md`.
5. Log recall results until the concept is both explainable and applied in two distinct prompts.

The topic list in the [System Design Primer](https://github.com/donnemartin/system-design-primer#system-design-topics-start-here) is a useful broad reference after a gap is identified.
The map above is intentionally organized around interview decisions instead of encyclopedia sections.
