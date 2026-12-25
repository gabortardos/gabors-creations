# DressPilot

![DressPilot editorial project cover](../../assets/covers/dresspilot.svg)

**Status:** pre-release experiment, in development · editorial checkpoint 15 December 2026

A wardrobe companion experiment combining weather, calendar context, user profiles and AI-generated clothing suggestions.

## Why I started

A seemingly simple question — what should I wear? — became a practical way to explore context-aware automation.

## What the project does

The prototype brings together weather, calendars, persistent profiles and Telegram delivery. The underlying challenge is making sure the right context is available when the AI makes a recommendation.

## Development journey and current status

The personal V1 is in integration stabilization and not released; development has resumed on selected foundations, including location matching and coordinate extraction. Recommendation quality and individualized authentication remain incomplete; it is not a finished multi-user product.

## Technologies and approach

Make.com, Telegram, weather and calendar integrations, AI reasoning.

## What this project demonstrates

**No-code orchestration & context engineering.** Connect heterogeneous data sources, persistent profiles and AI reasoning into a user-facing assistant.

**Evidence:** Pre-release experiment with renewed foundational work on location matching and coordinate extraction; recommendation quality and authentication remain unfinished.

**Key lesson:** Context freshness, identity isolation and reliable data handoffs are prerequisites to high-quality AI recommendations.

## What's next

Refine context preparation, authentication and recommendation quality if the project progresses toward a product.

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Personal V1 integration stabilization; not released as a production service. Calendar, Open-Meteo and Telegram integration, structured LLM stages, persistent profiles and geography-aware routing have scoped evidence. Google Places provider integration and multi-location acceptance remain open. Per-user OAuth and hybrid coded provider/validation services are future work.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
