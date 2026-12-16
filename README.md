# DAWN • Distributed news processing

Chenyu Zhang and Alan Morelos built a distributed pipeline for collecting news and producing summaries. The project separates work distribution from the logic that turns articles into a digest.

## How it works

Start with [the crawler leader](server-crawler/crawler_leader.py) and [worker](server-crawler/crawler_worker.py). Follow a batch to [the summarizer leader](server-summarizer/summarizer_leader.py), then examine [state management](server-summarizer/state_manager.py) alongside [the single-service version](server-summarizer-no-replication-implementation/main.py).

For a controlled comparison, use a fixed batch of local article fixtures. Record assigned IDs and completed IDs before and after a worker interruption. Check for dropped or repeated items separately from summary quality.

## Offline check

```sh
python3 -m compileall -q server-crawler server-summarizer
```

## Results and limits

This checks Python syntax. The [React interface](client/src/components/CrawlerInterface.js) and historical service instructions describe a multi-process run. Failover and digest delivery have not been measured here.

[Service setup and ports at the original revision](https://github.com/thechenyuzhang/dawn/blob/4aaa38e0ff89f68778ff93eea3244f256efbbb22/README.md)
