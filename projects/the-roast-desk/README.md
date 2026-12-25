# The Roast Desk

![The Roast Desk editorial project cover](../../assets/covers/the-roast-desk.svg)

**Status:** live · editorial checkpoint 15 December 2026

A live Telegram comedy bot combining AI-generated roasts, conversational context and automation.

## Why I started

This began as a tiny joke generator. When people asked for another joke without repeating the subject, it became a much more interesting exercise in conversational AI.

## What the project does

The bot interprets requests, produces and edits jokes, remembers conversational context and tracks usage. It also distinguishes supported requests from ordinary messages.

## Development journey and current status

The owner confirms a real live application. Recent development focused on response reliability and handling empty model output. Optional voice comedy and audio reuse are ideas under development, not released features.

## Technologies and approach

Telegram, Make.com, AI generation, persistent workflow state.

## What this project demonstrates

**Conversational AI & operational reliability.** Move from a single prompt to an actual user-facing service with intent recognition, follow-up context, output review and workflow resilience.

**Evidence:** Owner-confirmed live Telegram bot; normal joke, follow-up and help flows documented. Optional voice is not shipped.

**Key lesson:** Conversational memory and graceful handling of bad or empty outputs matter just as much as model creativity.

## What's next

Improve reliability, comedic variety and evaluate optional high-quality voice delivery.

## Explore

[Open the published project destination](https://t.me/GRoasting2bot)

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Live Telegram application with three-stage OpenAI intent/writer/editor orchestration, JSON Schema, Make routers, persistent user memory, joke logs and token telemetry. Negative-path fallback acceptance remains open. Proposed hybrid Python/TypeScript services, OAuth, MCP and cached audio are future work.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
