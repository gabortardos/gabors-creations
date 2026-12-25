# DressPilot

![DressPilot editorial project cover](../../assets/covers/dresspilot.svg)

**Status:** personal V1 integration stabilization · editorial checkpoint 25 December 2026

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

## V2 vision — from wardrobe assistant to personal lifestyle intelligence

**Proposed future product, not implemented in the personal V1.** The ambition is a generally available personal assistant, with clothing as its first useful domain rather than its ultimate limit.

Users would sign in with their own Google account and explicitly authorize the services they want to connect. Each person would have an isolated profile, wardrobe inventory, preferences, calendar context and optional location permissions. Google sign-in establishes identity; Calendar access requires separate scoped consent, and location access must be optional and revocable. Individual OAuth tokens, consent, deletion, account lifecycle and tenant isolation require professional implementation and testing.

| Proposed capability | User experience |
|---|---|
| Digital wardrobe | Catalogue owned clothes, shoes and accessories, with photos, categories, seasons, availability and personal preferences. Suggest outfits from things the user actually owns. |
| On-demand assistant | Ask suddenly what to wear, what to pack, what an event requires, or how to prepare for a change of plans. Ask clarifying questions when context is ambiguous. |
| Proactive recommendations | Opt-in morning briefings and alerts triggered by calendar changes, weather, location changes or upcoming events, with quiet hours and notification controls. |
| Travel and packing | Interpret trip dates, destinations, itinerary and forecast; suggest packing lists and clothing combinations, considering indoor/outdoor activities and transport. |
| Personal planning | Extend beyond fashion to preparation reminders, schedule-aware advice and travel assistance using user-approved context. |
| Adaptive preferences | Let users correct advice, refine preferences and manage stored data; avoid treating inferred information as fact. |

**Proposed engineering:** a hybrid Make.com plus individually coded Python/TypeScript service architecture, with authenticated provider adapters, separate account and consent management, a structured wardrobe catalogue, bounded background jobs, geolocation with explicit permissions, weather/calendar normalization, cache freshness and notification deduplication. Use typed logic for dates, wardrobe constraints and permissions; LLMs interpret natural-language intent and synthesize useful advice. Optional permission-scoped MCP tools could expose approved capabilities.

This pattern could also support personal productivity, field work, itinerary preparation and event-aware assistance. No multi-user launch, comprehensive wardrobe database, proactive alert system or production OAuth integration is claimed today.

## What's next

Refine context preparation, authentication and recommendation quality if the project progresses toward a product.

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Personal V1 integration stabilization; not released as a production service. Calendar, Open-Meteo and Telegram integration, structured LLM stages, persistent profiles and geography-aware routing have scoped evidence. Google Places provider integration and multi-location acceptance remain open. Per-user OAuth and hybrid coded provider/validation services are future work.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
