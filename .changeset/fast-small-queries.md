---
"gh-proxy": patch
---

Reads no longer time out on pull requests with many checks. GitHub abandons a GraphQL query after about 10 seconds with a 502 or 504, and one query held up to 30 pull requests, or a whole search page, with every row's checks and reviews. A search page of 17 pull requests with about 65 checks each failed on every refresh, so Review kept showing a day-old Review Queue. Queries now hold 4 pull requests and run 4 at a time, and a search reads its page first, then its rows' reviews and checks. That search takes about 3 seconds, and `pr status` for 16 pull requests takes about 3 seconds instead of 6. Each query still costs 1 point, so a refresh costs a few more points than before.
