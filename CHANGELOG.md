# Changelog

## 1.0.9

- Adds .NET 11. Multi-target libraries keep their existing frameworks and add net11. Single-target libraries are net11.


## 1.0.8

- Align the documented pack artifact version with the library version
- Re-validate enqueue, retry, dead letter, DrainAsync, and SQLite persist (18 tests)

## 1.0.3

- Rebrand package metadata and catalog references to MauiEssentials.


## 1.0.2

- LLM-friendly README, llms.txt, AGENTS.md, and improved NuGet title/tags for coding-agent discoverability.

## 1.0.1

- Add the NuGet package link and badge to the README

## 1.0.0

- Durable SQLite job queue for .NET MAUI on iOS and Android
- Typed `IJob` / `IJobHandler<T>` with DI, named queues, and priority
- Success deletes the row; failure retries with exponential backoff
- Dead-letter queue, replay, abort, and idempotency keys
- Process-death lease recovery, delayed jobs, and a network gate
- In-process worker plus `DrainAsync` for tests and OS background wakes
