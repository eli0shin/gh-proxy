# gh-proxy

## 0.2.1

### Patch Changes

- [#3](https://github.com/eli0shin/gh-proxy/pull/3) [`5526337`](https://github.com/eli0shin/gh-proxy/commit/55263377fe2cafc91c58d49e9f8c201b030988a9) Thanks [@eli0shin](https://github.com/eli0shin)! - Reads no longer time out on pull requests with many checks. GitHub abandons a GraphQL query after about 10 seconds with a 502 or 504, and one query held up to 30 pull requests, or a whole search page, with every row's checks and reviews. A search page of 17 pull requests with about 65 checks each failed on every refresh, so Review kept showing a day-old Review Queue. Queries now hold 4 pull requests and run 4 at a time, and a search reads its page first, then its rows' reviews and checks. That search takes about 3 seconds, and `pr status` for 16 pull requests takes about 3 seconds instead of 6. Each query still costs 1 point, so a refresh costs a few more points than before.

## 0.2.0

### Minor Changes

- [#1](https://github.com/eli0shin/gh-proxy/pull/1) [`c9dcf8e`](https://github.com/eli0shin/gh-proxy/commit/c9dcf8e097ecbd5249f592ff192042037f42946d) Thanks [@eli0shin](https://github.com/eli0shin)! - Targets without a host now use gh's default host: `GH_HOST`, else the only host gh is signed in to, else github.com. Before, they always used github.com, so an account signed in only to GitHub Enterprise could not search or use `owner/repo` targets without `--host`. Processes that open a new cache at the same moment no longer fail with `database is locked`.

## 0.1.0

### Minor Changes

- Initial release of `ghp`: a shared, cached, batched GitHub reader. Commands `pr status`, `pr find`, `pr details`, `search`, `branch-tip`, `runs`, `repo`, `whoami`, `invalidate`, and `stats` replace the per-process `gh` reads of PR Watch, Review, and agent-status. A cross-process SQLite cache with single-flight refresh leases and a shared rate-limit gate means one batched request per kind of read, however many processes poll.
