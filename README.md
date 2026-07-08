# Trending Papers Digest — Architecture

**Goal:** fetch recent AI/ML papers from arXiv and Semantic Scholar, rank them, get an AI summary for each with Mistral, and output one readable digest.

## How it flows

Two triggers start the workflow: a manual one for testing, and a daily schedule at 8AM. Both feed into two parallel branches.

Branch 1 hits the arXiv API for the newest submissions in AI/ML categories, converts the XML response into JSON, then cleans it into a simple structure (title, authors, summary, link).

Branch 2 hits the Semantic Scholar API, which also returns citation counts — a real signal of impact, not just recency. It gets cleaned into the same structure, tagged with its source.

Both branches merge into one list, get sorted by date, then capped to the top 8 papers so the AI step doesn't run wild on cost.

Each of those 8 papers goes through Mistral's chat API, which writes a 3-bullet analysis (core contribution, why it matters, who should care). The analysis gets reattached to its paper, all papers get combined back into one array, and a final step turns that array into one clean text digest.

The last node is just an endpoint — open it after running to see the final `report` field.

## Why two sources

arXiv alone only tells you what's newest, not what's actually getting attention. Semantic Scholar's citation count fills that gap. Combined, they're a decent proxy for "trending."

## Credential needed

The Mistral AI Analysis node needs an HTTP Header Auth credential — header `Authorization`, value `Bearer YOUR_MISTRAL_KEY`.

## To run

Import the JSON, add the credential, hit Execute Workflow, then check the Executions tab or the Done node for the output.
