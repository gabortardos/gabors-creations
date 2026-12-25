# The Roast Desk

![The Roast Desk editorial project cover](../../assets/covers/the-roast-desk.svg)

**Status:** live · editorial checkpoint 25 December 2026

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

## Roadmap — from a roast bot to an autonomous multimedia satire desk

The long-term vision is a creative content operation, not simply a Telegram bot. The existing text workflow is live; the following is the documented remaining roadmap, with its current reliability phase taking priority over feature expansion.

| Development step | Planned outcome |
|---|---|
| Phase 2 — reliability and modularization | Complete negative-path output validation, error isolation, bounded retries and duplicate prevention; extract reusable generation services and build regression/evaluation scenarios. |
| V6 — quality engine | Add an independent critic, originality and punchline assessment, repetition/factual-risk checks and bounded rewrites. Human judgment remains important because comedy is subjective. |
| V7 — personalization | Learn preferred styles, intensity and callback themes, retain compact per-user preferences with reset controls. |
| V8 — multi-format studio | Route to specialized generators for one-liners, roast bursts, mock headlines, fake press releases clearly labelled as satire, social captions, monologues and meme copy. |
| V9 — topical intelligence | Scan current news and trend sources on a recurring or near-real-time basis through approved RSS feeds and APIs. Normalize and deduplicate stories, store sources and timestamps, score freshness and comedic potential, build factual briefs and expire stale topics. Support requested current-event jokes and system-led topic selection. |
| V10 — content studio and publishing | Plan an editorial calendar, choose formats and channels, generate, critique and edit, obtain human approval, publish through authorized integrations and measure performance. Potential channels include Telegram, a website and social platforms where permitted. |
| V11 — visual satire and memes | Create meme concepts, humorous AI-generated images, illustrated roast cards, parody posters and magazine-style graphics. Generate or compose images, verify visual quality and text legibility, distinguish satire from factual claims, and publish approved versions. |
| Optional voice | High-quality original synthetic comedian voices, multilingual evaluation, comedic timing, on-demand audio generation and cache-first reuse of approved media. |
| V12 — product layer | When scale warrants it, explore access controls, quotas, subscriptions, analytics, admin dashboards, reusable model configuration and white-label/API offerings. Advanced admin reporting remains scale-dependent. |

**Long-term proposed system:** news/trend collector → traceable TopicBank → content planner → format-specific writer/image generator → independent critic → editor → human approval → authorized publishing → performance feedback.

The engineering direction includes typed hybrid services, REST interfaces, optional MCP-compatible tools, provider abstraction, authenticated publishing connections, cost accounting and separate text/image/audio pipelines. Factual source briefs, satire labeling, rights checks, sensitive-topic review, platform rules and human approval matter before publication. No real-time news scanning, autonomous posting, meme/image-generation pipeline, voice service or monetization is claimed as released.

The reusable value goes beyond comedy: the same pattern can support brand content, internal communications, customer engagement, knowledge assistants and editorial operations.

## What's next

Improve reliability, comedic variety and evaluate optional high-quality voice delivery.

## Explore

[Open the published project destination](https://t.me/GRoasting2bot)

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Live Telegram application with three-stage OpenAI intent/writer/editor orchestration, JSON Schema, Make routers, persistent user memory, joke logs and token telemetry. Negative-path fallback acceptance remains open. Proposed hybrid Python/TypeScript services, OAuth, MCP and cached audio are future work.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
