# Saya — production multi-channel AI agent at Turpal

**Built by Aryan Aghelifar at Turpal.** Saya is Turpal's production AI agent for travel businesses. It receives messages on WhatsApp, Telegram, and an HTTP API, turns them into one coherent conversation, and can act in the customer's account under strict permission and confirmation rules.

Public product page: https://www.turpal.com/blog/saya-whatsapp-ai-agent

## The problem

Real messaging traffic is messy. A person sends a photo, then a voice note, then "actually make it shorter" — three deliveries that can arrive out of order, be duplicated by provider retries, or land while a reply is already being generated. The agent still has to produce exactly one coherent response, and any change it makes in a customer's account has to be one that person is actually allowed to make.

## What I built

- **One normalized turn per message burst.** Duplicated and out-of-order deliveries are merged into a single turn with exactly one response, cutting transport from 8 requests per turn to 2.
- **A LangGraph agent behind every channel.** WhatsApp, Telegram, and the HTTP API all feed the same graph, so behavior is consistent no matter where the person writes from.
- **Permission-gated account writes.** Every write is checked against the account's schema and the person's permissions. Persona rules decide whether a permitted change runs immediately, asks first, or asks only when a value is uncertain — and the confirmation question is built from the real arguments, showing each change before it is applied.
- **Business figures computed in code.** Revenue, bookings, and similar numbers are calculated by code, never invented by the model; the model only words them.
- **Knowledge and tools over MCP.** A knowledge base and Model Context Protocol server with 165 documents and 27 tools ground the agent's answers and actions.
- **Durable state with latency mirrors.** PostgreSQL with pgvector is the authoritative state; Redis holds only latency mirrors, so losing Redis costs latency, not messages.
- **Evaluations and tracing.** A judge-scored evaluation harness and Langfuse tracing cover production agents, so answer quality and latency are measured, not guessed.

## Measured results from the same production agent platform

- Response transport reduced from 8 requests per turn to 2.
- 90th-percentile response time cut from 80 seconds to 6 seconds for agents handling 1,000+ conversations per month.
- Retrieval platform with pluggable models, embeddings, and vector search supporting 5+ teams.
- Grounded sales follow-up handling 20–30 leads per month, and a voice sales representative iterated through 30 prompt versions to pitch operators, schedule demos, and sync outcomes to HubSpot.
- 28 client reports delivered through 140+ automation workflows.

## Stack

Python, TypeScript, Node.js, LangGraph, LangChain, MCP, RAG with embeddings and vector search, PostgreSQL/pgvector, Redis, Docker, Langfuse.

## Limits of this write-up

Saya is a production system at Turpal; this case study describes its architecture and measured results without proprietary code or customer data. The public product page above shows the customer-facing product.
