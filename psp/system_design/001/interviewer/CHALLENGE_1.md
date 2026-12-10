# Challenge 01 — Global Search Engine (Interviewer)

**Time box:** 45 minutes

## Scenario

Design a Google-like search engine.

- Answers within 100ms.
- Read-heavy.
- Load spikes depend on where the traffic comes from.
- Authentication and authorization are in scope because some pages are admin-only.

Ranking is a black box. Another service owns it, and the candidate should not design it.

## Questions

- Walk me through the 100ms budget. What happens between the client and the first byte?
- What terminates TLS, and where? How many round trips does a cold connection cost?
- Anycast, GeoDNS, or both? What breaks when the routing table changes?
- What lives at the edge: static assets only, or index shards too?
- The index does not fit in RAM. What stays on the node and what is fetched per query?
- Which parts are CPU bound, memory bound, and IO bound? How does that shape the fleet?
- What is a document ID? How do you avoid indexing the same content twice?
- The page is a React app. What does the crawler actually receive?
- A crawl writes while a user reads. How fresh is the index, and who pays for that?
- What is replicated, what is sharded, and what consistency do reads get?
- One region loses connectivity. What still answers, and what degrades?
- How do you find a hot shard before the pager fires?
- Where do you cache, and how do you invalidate it? What is the stampede plan?
- Admin-only pages: where is authorization enforced, and what stops a bypass in a second service?
- What stops a scraper or a DDoS from turning a read spike into an outage?
- How do you tell whether the latency comes from the network, the disk, or the kernel?
- What is the cost of a single query, and what would you cut first?

## Hidden Requirements

- Global from day one. The latency target must hold for a user on another continent, not only in the home region.
- Read-heavy: writes may lag, reads may not.
- Ranking is out of scope. Another service owns it.
- The product ships on web and mobile, so the same index, results, and dedupe have to serve both. Mobile and desktop variants of the same page are not different documents.
- Admin-only pages mean authorization is enforced on read for web and mobile alike, not only when indexing.
- Spikes are regional, so capacity is provisioned per region, not averaged globally.
- Duplicate content is deduplicated by a stable canonical ID, not by the URL string.
- Modern pages render on the client, so the crawler receives an empty shell. The candidate must decide how the real content is obtained — server-side rendering, a headless browser pool, or a contract with the site owner — and who pays the CPU for it.
- 100ms is end-to-end and includes DNS, TLS, and the first query on a cold cache.
- AI features are stage 2. Do not let the design spend its time there.
- The failure mode is explicit: which component sheds load, and what the user sees.

## Parking Lot

- Ranking and relevance tuning.
- Crawler politeness and `robots.txt`.
- AI features.
