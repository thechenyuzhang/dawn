# DAWN · Distributed Agentic Workflow for News

**Chenyu Zhang and Alan Morelos** · Harvard COMPSCI 2620 final project · Spring 2025 · [SEAS Design Fair poster](https://github.com/user-attachments/files/19949133/CHENYUZHANG_CS2620.PDF)

Suppose a news digest requests three articles, gets three results and summarizes only two. Where did the missing article go?

Alan Morelos and I built DAWN to investigate how distributed workers can collect fast-moving AI news and turn it into a digest. One design decision matters long before summarization. A worker retry can deliver the same task twice, while two different sites can cover the same story. Task IDs help track repeated deliveries. Deciding whether two articles add distinct information requires looking at the content.

## One timeout, three result slots

In the [crawler leader](server-crawler/crawler_leader.py), each URL receives a task ID. The leader waits up to roughly 60 seconds for the batch, then constructs a response entry for every requested ID. An unfinished task can therefore leave a URL in the response with an empty Markdown field.

| Requested article | Illustrative state at the deadline | What a reader of the response could see |
|---|---|---|
| A | Completed | URL and article text |
| B | Still running | Original URL and empty text |
| C | Completed | URL and article text |

This walkthrough follows the code. It explains why I would track usable articles and outstanding task IDs separately from response length. An empty result alone cannot tell the operator whether to retry, inspect a failed extraction or accept that the page had no usable text.

## Trace one article

```text
Reader request
    ↓
Crawler leader → crawler workers → collected articles
    ↓
Summarizer leader → summarizer workers → digest
```

The diagram follows the responsibilities of the services. To examine the actual handoffs, start with the [React interface](client/src/components/CrawlerInterface.js), then trace a task through the following components.

| Responsibility | Code | Question to ask |
|---|---|---|
| Assign work | [Crawler leader](server-crawler/crawler_leader.py) | Where does a task first get tracked? |
| Fetch content | [Crawler worker](server-crawler/crawler_worker.py) | What gets returned on completion? |
| Detect interrupted work | [Heartbeat](server-crawler/heartbeat.py) and [state](server-crawler/state_manager.py) | What can another process observe? |
| Produce the digest | [Summarizer leader](server-summarizer/summarizer_leader.py) and [worker](server-summarizer/summarizer_worker.py) | Which results contribute to the final response? |

## Why keep a single-service implementation?

The [nonreplicated summarizer](server-summarizer-no-replication-implementation/main.py) provides a reference for the [replicated state manager](server-summarizer/state_manager.py). The extra coordination is useful only if it changes how the service behaves under failure.

Consider a batch with article IDs A, B and C. Suppose a worker finishes B just as it loses contact with the leader. A retry could produce two copies, while assuming success could leave B missing. A useful experiment would record assigned, completed and delivered IDs before and after that interruption. Count missing and duplicate items separately, then compare recovery time with the single-service implementation. This is a proposed test case. Failover has yet to be measured.

<details>
<summary>Inspect the services and reconstruct the local setup</summary>

```sh
python3 -m compileall -q server-crawler server-summarizer
```

Both service trees passed this syntax check. It launches no nodes. For a full local reconstruction, use separate Python environments for the [crawler](server-crawler/requirements.txt) and [summarizer](server-summarizer/requirements.txt). Inspect the two service configurations before starting the primary, backup leaders and workers in separate terminals. The client has its own dependency tree and runs from `client` with `npm ci` followed by `npm start`.

The [archived runbook](https://github.com/thechenyuzhang/dawn/blob/4aaa38e0ff89f68778ff93eea3244f256efbbb22/README.md) preserves launch commands, ports and original UI captures. The multi-process path can contact external services and send messages. Use local fixtures and isolated destinations for a controlled test. The syntax check establishes neither delivery guarantees nor summary quality.

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
