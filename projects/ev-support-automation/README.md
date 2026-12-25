# EV Support Automation

![EV Support Automation editorial project cover](../../assets/covers/ev-support-automation.svg)

**Status:** working prototype · editorial checkpoint 25 December 2026

An independent AI-assisted email support workflow using structured knowledge, response generation and escalation.

## Why I started

Years of customer service experience made me curious about a recurring problem: how can routine questions be answered more efficiently while still recognizing when a person needs to intervene?

## What the project does

The working email model receives requests, uses a scenario-based knowledge base to generate answers, records ticket information and supports escalation. It is an independent prototype, not an official system of any previous employer.

## Development journey and current status

The email request/reply workflow has been demonstrated. A Telegram channel and improved intent recognition are possible next experiments; neither is represented as implemented.

## Technologies and approach

Make.com, conversational AI, email and structured knowledge.

## What this project demonstrates

**Applied AI & business process improvement.** Use customer-service experience to design a knowledge-grounded workflow that separates AI assistance from operational routing and human judgment.

**Evidence:** Working email request/reply prototype with a documented 102-scenario knowledge base; no claimed production deployment or measured savings.

**Key lesson:** A useful support automation must recognize uncertainty and preserve escalation rather than simply generate confident answers.

## Concept overview

![Published conceptual diagram of an AI-assisted support workflow](../../assets/media/ev-support-concept.svg)

*Public-safe conceptual diagram of customer intake, knowledge, decisions and human escalation.*

## Origin — from frontline operations to a better service model

This independent project grew out of my previous work as a CX Specialist at EVA Global on the IONITY EV-charging project. Working inside a real customer-service operation gave me direct insight into recurring questions, knowledge gaps, manual work, escalation boundaries and the relationship between response quality and operational cost. I wanted to explore whether a better workflow could answer routine requests consistently while leaving complex or sensitive situations to people.

This is not an official system of IONITY or EVA Global, nor a deployment or endorsement by either company. The prototype was built independently.

## Organizational value — much more than an email bot

The workflow pattern is transferable to organizations with repeatable service requests: logistics, retail, hospitality, utilities, real estate, B2B service desks and internal employee support. Adapt the knowledge base, intent categories, authorization and handoff rules to each operation rather than forcing every company into the same template.

| Potential improvement | How it could create value |
|---|---|
| Understand the operation first | Map request volumes, manual steps, recurring exceptions, queues and bottlenecks; identify where automation is appropriate and where human expertise is essential. |
| Integrate with existing workflows | Assist agents with grounded drafts, classification and suggested next steps, then progressively automate approved low-risk requests; integrate with existing ticketing, CRM and reporting rather than replacing everything. |
| Reduce avoidable workload | Cut repetitive lookup, copying, triage and administration; reserve staff capacity for complex cases, relationship management, sales and service improvement. |
| Improve service quality and availability | More consistent responses, faster handling of eligible requests, multilingual assistance and controlled escalation, subject to quality and coverage validation. |
| Strengthen management visibility | Track reasons for contact, unresolved cases, escalation rates, repeat requests, response quality and operational cost; identify the upstream causes of unnecessary support demand. |
| Create a competitive advantage | Where verified net savings are realized, reinvest in products, service quality, growth or further innovation, or improve profitability. Faster service and better capacity may strengthen competitiveness independently of cost savings. |

### How I would quantify the business case

Start with a measured baseline: volume, handling time, labor and operating costs, service levels, quality, rework and escalation. Pilot a well-defined set of low-risk intents and measure safe resolution, review effort, errors, repeat contacts and customer outcomes. Compare the total cost of the new workflow (models, integrations, engineering, supervision, maintenance and compliance) with the existing operation.

For illustration only, 10,000 monthly cases at six minutes each represent 1,000 handling hours. If 40% could be safely resolved without manual handling, the gross capacity opportunity would be 400 hours/month before review, exceptions, implementation and operating overhead. This is a hypothetical scenario, not a measured result of this prototype or a promise of headcount reduction. Recovered capacity becomes cash savings or profit only when the organization actually realizes that benefit; redeployment and service improvement are alternative outcomes.

My strength is diagnosing the process, designing a better operating model, prioritizing the opportunities and managing the transformation. Professional IT, security, legal/compliance and service-domain teams are necessary to turn an experimental workflow into a reliable production system.

**Future direction:** channel-independent support, richer semantic retrieval, CRM/ticketing integration, typed coded decision services, permission-limited MCP/API tools, authenticated multi-tenant access, quality monitoring and human escalation. All production economics, security, regulatory compliance and organization-specific deployment remain to be validated.

## What's next

Improve recognition and responses; consider a Telegram demonstration while retaining appropriate human escalation.

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Working Gmail/Make AI Agent prototype with scenario retrieval, typed decisions, deterministic reply/escalation routing and Google Sheets reporting. December KB candidate: 109 topics and 56 draft retrieval documents, not yet deployed. Proposed Responses API, semantic retrieval, typed backend, scoped OAuth and MCP tools are future work.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
