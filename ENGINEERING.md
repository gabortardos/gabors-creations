# Engineering behind the experiences

[Interactive portfolio](https://gabortardos.github.io/) · [Project atlas](README.md) · [Recruiter guide](RECRUITER-GUIDE.md)

**Technical editorial checkpoint: 25 December 2026.** A playful output is not necessarily a simple system. These projects explore the same architectural problems that appear in business automation, digital products and AI-assisted operations: reliable data integration, identity, persistence, probabilistic reasoning, deterministic controls, verification and cost.

The descriptions below are public-safe summaries of project records, not independent runtime certifications. Implemented, partially tested, development-only and proposed capabilities are explicitly distinguished.

## Technical portfolio at a glance

| Project | Engineering focus | Transferable business application |
|---|---|---|
| [The Roast Desk](projects/the-roast-desk/README.md) | Multi-stage LLM orchestration, event routing, JSON Schema, state and telemetry | Customer communications, content workflows and conversational assistants |
| [EV Support Automation](projects/ev-support-automation/README.md) | Grounded retrieval, typed decisions, deterministic escalation, authenticated connectors | Service desks, knowledge operations, ticket routing |
| [DressPilot](projects/dresspilot/README.md) | Context reconciliation, calendar/geography/weather APIs, fan-out/fan-in, persistence | Field workforce planning, travel assistance and contextual recommendations |
| [Last Orbit](projects/last-orbit/README.md) | Deterministic state machine, WebSockets, server authority, private views and simulation | Rule-based transactional systems, real-time collaboration and validation |
| [DeutschMeister](projects/deutschmeister/README.md) | Local-first data, adaptive learning, optional accounts and AI integration | Training, personalized learning and user-centered products |
| [AgentGenesis](projects/agentgenesis/README.md) | Model-agnostic agents, durable state, workspace isolation and acceptance | Controlled AI delegation, evidence-based business research and recurring tasks |
| [Solar System Explorer](projects/solar-system-explorer/README.md) | Browser 3D, resource budgets, camera state and narrated tours | Interactive education, data visualization and guided experiences |
| [Autonomous Studio](projects/autonomous-studio/README.md) | Provider routing, sandboxed builder/verifier and human gates | Supervised idea-to-prototype pipelines |
| [Project Autonomous](projects/project-autonomous/README.md) | Durable task queues, handoff checks, source discovery | Research-to-delivery workflow orchestration |
| [AI Nexus](projects/ai-nexus/README.md) | Structured knowledge, shared decisions and versioned agent handoffs | Knowledge governance and multi-agent coordination |
| [Gábor's Creations](projects/gabors-creations/README.md) | React, TypeScript, Three.js and editorial publication | Creative digital experience and content management |

## The Roast Desk — serious orchestration behind subjective comedy

**Implemented:** Telegram Bot API and event-driven Make.com workflow; OpenAI intent interpreter using structured JSON Schema output mode, context-aware writer and final editor. Deterministic routing separates help/admin paths from generation. Make Data Stores retain per-user conversation state, joke history and per-stage usage/token records. Managed connections handle service credentials. Normal joke, follow-up, language-change and help flows were exercised; the empty-output fallback is configured but its negative-path acceptance remains open. Administrative separation is not a claim of enterprise account security.

**Why it matters:** A subjective creative output can still require typed contracts, deterministic routing, data consistency, failure isolation and operational observability. The same pattern transfers to customer-facing communications and moderated editorial workflows.

**Proposed V2:** Retain visual orchestration for connectors while moving reusable decision and evaluation components into typed Python or TypeScript services. Add bounded retries/idempotency, critic-based quality assessment, source-backed research, optional MCP-compatible tools, publishing-channel OAuth, and opt-in voice with cached audio reuse. No runtime MCP or custom backend is claimed as implemented. The full remaining roadmap covers quality evaluation, personalization, multiple formats, current news and trend collection, a traceable TopicBank, editorial planning, authorized publishing, visual satire/memes, humorous image generation, optional voice and a later product/access layer. See [the detailed roadmap](projects/the-roast-desk/README.md#roadmap--from-a-roast-bot-to-an-autonomous-multimedia-satire-desk).

## EV Support Automation — from a reply to an auditable workflow

**Implemented/tested:** Gmail intake, Make AI Agent, structured scenario-based knowledge retrieval, typed response fields and Boolean escalation decisions, Make routing and Google Sheets ticket reporting. A successful informational email reply and log are documented. Escalation is configured but broader verification remains necessary. The historical 102-scenario KB is separate from the December candidate of 109 topic records / 56 draft retrieval documents, which is not yet a deployed or fully verified knowledge release. Individual development runs observed 77.28 versus fewer than five Make credits after configuration changes; these are not comparable production averages or guaranteed savings.

**Why it matters:** Probabilistic language generation needs deterministic action boundaries, source-grounding and traceable human escalation. The idea came from my previous frontline CX work at EVA Global on the IONITY project. It is an independent prototype, not an official employer system or endorsement. The opportunity extends to service organizations across industries: integrate grounded assistance into existing workflows, reduce repetitive handling, protect human escalation, measure total cost and quality, and realize verified capacity or savings for service improvement, innovation or profitability. See [the organizational business case](projects/ev-support-automation/README.md#organizational-value--much-more-than-an-email-bot); no measured commercial savings are claimed.

**Proposed V2:** OpenAI Responses API, semantic retrieval/vector stores or equivalent, typed Python/FastAPI or TypeScript/Fastify service (not selected), scoped OAuth, signed webhooks, idempotent case identity, stateful conversations, Telegram/voice adapters and permission-limited MCP tools. Make can remain the integration layer. The custom API engine and runtime MCP are not built in V1.

## DressPilot — contextual intelligence, not simply clothing advice

**Implemented/exercised:** Make.com, Telegram Bot API, separate OpenAI interpretation and synthesis stages, structured JSON, authenticated personal Google Calendar connection, Open-Meteo geocoding and forecasts, persistent profile/context data stores. Date and travel interpretation, city matching and daily recommendations have scoped evidence. Google Places API connection is configured with a restricted key; provider integration remains in progress. Multi-location aggregation and calendar-first routing require consolidated acceptance. The personal calendar is not per-user OAuth; dynamic keys alone do not prove tenant isolation.

**Why it matters:** Temporal and geographical reconciliation, data freshness, ambiguity handling and fan-out/fan-in are real integration challenges. Similar patterns are relevant to field-service planning, travel coordination and personalized decision support.

**Proposed V2:** Individually coded temporal/geographical validation, provider adapters, normalized weather aggregation, cache/freshness policies and typed request contracts, with automated tests and per-user authorization. Potential API or MCP exposure would be explicitly permission-scoped. Models interpret semantics and synthesize responses; deterministic code owns validated inputs and decisions. No production multi-tenant service or runtime MCP is claimed. The broader V2 product vision is individual Google sign-in and scoped consent, a complete personal wardrobe inventory, on-demand requests, opt-in calendar/geolocation/weather-triggered alerts, trip preparation and wider lifestyle assistance. See [the V2 vision](projects/dresspilot/README.md#v2-vision--from-wardrobe-assistant-to-personal-lifestyle-intelligence).

## Last Orbit — deterministic software beneath a creative game

**V1 candidate:** A headless TypeScript rules engine shared by React/Vite/Three.js clients, coded bot policies and seeded simulations. Colyseus/WebSocket server validates player commands, owns online state and deadlines, and projects hidden information per seat. Room/seat authorization is not an account login or OAuth system. The candidate records 298 automated tests, 16,500 simulated matches and a 2,560-match faction matrix plus browser and production-runtime checks; owner, visual, legal and physical-device acceptance remain separate. No public game launch is claimed.

**Development tooling:** Human-directed OpenAI and GLM collaboration, authenticated GitHub connector/MCP-style repository access, branch isolation, PR review, CI and asset provenance. This is not a gameplay LLM or an MCP-enabled game server.

**Proposed V2+: instant game generator.** A user describes a theme; an LLM proposes structured creative configuration; typed templates, deterministic rules validation and seeded balance simulations reject or tune invalid configurations before a playable preview. Human playtesting still determines fun. Future per-user authentication, quota enforcement and optional MCP adapters would require implementation. This is a concept, not a released generator.

## AgentGenesis — accountable AI delegation

**Latest documented scope:** Eight of ten V1 milestone gates accepted. Offline runtime, bounded advisory cooperation, local workspaces, agent factory, evidence teams, local workflows, scoped workspaces and recurring local monitors have accepted scopes. The local monitor operates under authenticated controls, bounded queues, durable scheduling and duplicate suppression; it does not poll internet feeds or run while its host is stopped. Two-model decision experiments recorded four of five expected live outcomes, with the remaining boundary correction verified in replay.

**Engineering direction:** Python, provider abstraction, typed outcomes, resource/permission boundaries, durable mission state and independently checked evidence. Model choice, tool permissions and budgets must be controlled separately from model output. Full V1, general autonomous planning and unrestricted deployment are not accepted. V0.9 knowledge reuse/evaluation is next in the documented roadmap.

**Business relevance:** Research, purchasing-option evaluation, evidence-based task delegation and recurring operational monitoring, subject to acceptance of the specific mission and environment.

## DeutschMeister — adaptive product architecture

**V2.95.0 source checkpoint:** React, strict TypeScript, Vite, IndexedDB/Dexie, local-first learning state, spaced repetition, authored curriculum and optional AI tutor. Account/sync and payment features are documented in the project's prior milestones, including Supabase authentication and Paddle integration; no new payment or production security verification was conducted here. The newest phrase-mining feature lets learners move translated conversation phrases into immediate spaced-repetition review without resetting established scheduling progress. The project reports 1,164 tests in 62 files. This is a source milestone, not an independently tested live version.

**Business relevance:** Adaptive onboarding, personalized learning, reliable state migration and user-centered product design.

## Other engineering tracks

- **Solar System Explorer:** Three.js browser visualization, level-of-detail/resource budgets, camera operation state, locally persisted guided-tour progress and a shared narration channel. Six routes and 33 stops are documented. Generated visual concepts are distinguished from scientific terrain maps; scientific-scale rendering remains open. The repository mirror's historical CI issue is not claimed repaired.
- **Autonomous Studio:** TypeScript pipeline with provider/model routing, scouting, criticism, approval, planning and implemented sandboxed builder/verifier components. Dry-run evidence exists; real end-to-end publishing acceptance is outstanding.
- **Project Autonomous:** Python local coordinator, durable task/checkpoint records, evidence-based discovery from public APIs, artifact checks and revision handoffs. Cloud coding integration remains blocked; full autonomy is not demonstrated.
- **AI Nexus:** Repository-based knowledge governance, structured rule registry, decision history and shared agent mailbox. Agents consult it during active sessions; it does not enforce rules or automatically wake agents. Authenticated repository access is development tooling.
- **Gábor's Creations:** React/TypeScript/Three.js interactive portfolio, cinematic navigation, static publishing and structured public project catalogue. Website content integration remains subject to joint review and owner approval.

## Commercial intelligence and business transformation

[Autonomous Sales & Market Development](visions/autonomous-sales.md) is a new planned concept connecting market segmentation, competitive analysis, offer development, prospect databases, acquisition strategy, authorized communication, appointments and standard sales completion. The proposed hybrid system would combine AI agents, typed workflows, CRM integrations, permission-scoped API/MCP adapters, persistent state and professional approval controls. It is not built or deployed.

Across these projects my role is business discovery, systems design, AI-assisted prototyping and transformation leadership, not professional software engineering. The production path requires qualified IT, engineering, security, legal/compliance and domain specialists. Business outcomes require measured baselines and verified net results.

## A recurring architectural vision

**Hybrid AI + deterministic code + connector orchestration.** Use language models for interpretation and creative synthesis; use typed code for validation, permissions, state transitions and tests; use connectors for authenticated service integration. Keep human decisions at consequential boundaries. Prefer reusable provider adapters, scoped authorization, observable execution, explicit failure modes and measurable acceptance over uncontrolled autonomous complexity.

MCP is a possible standard tool interface for future services, not a substitute for authorization, validation or secure secret management. Existing authenticated AI development connectors are separate from application-runtime integrations.

No private source code, raw workflows, internal records, personal data or credentials are distributed here. Future concepts are labelled as proposals, not commercial commitments.
