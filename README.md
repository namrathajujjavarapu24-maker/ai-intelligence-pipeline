# AI Intelligence Graph – Data Ingestion Pipeline

## Overview

An asynchronous, fault-tolerant ingestion pipeline designed to collect,
normalize, enrich and resolve AI ecosystem data including research papers,
startups, products, jobs and news.

## Architecture

Sources
↓
Async Crawlers
↓
Retry / Rate Limiting
↓
Raw Data
↓
Normalization
↓
LLM Extraction
↓
Entity Resolution
↓
Structured JSON / CSV
↓
Google Sheets

## Research Paper Pipeline

arXiv
→ asynchronous collection
→ deduplication
→ schema normalization
→ GitHub repository matching
→ GitHub metrics

## Resilience

The crawler implements:

- asyncio concurrency
- concurrency limits
- HTTP retry handling
- exponential backoff
- jitter
- 429 handling
- 5xx handling
- timeout handling

## 413 Handling

Large documents are divided into bounded chunks before LLM processing.

## LLM Fallback

Gemini Flash
→ Groq Llama
→ DeepSeek

The LLM is used for extraction rather than inventing source data.

## Freshness

News and jobs are filtered against a rolling 24-hour UTC cutoff.

## Entity Resolution

Raw entity names are normalized and mapped to canonical names.

Example:

Open AI
→ OpenAI

OpenAI, Inc.
→ OpenAI

## Scale Strategy

The crawler uses asynchronous workers and bounded concurrency.
The architecture can be horizontally scaled by adding workers and
partitioning source/page ranges.

## Data Quality

Every record retains its original source URL.
Records without verifiable information are not fabricated.

## Current Demo

- 1,000 research papers
- Fresh news dataset
- Fresh jobs dataset
- Startup dataset
- Product dataset
- Entity mapping log
