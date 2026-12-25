# Autonomous Studio

![Autonomous Studio editorial project cover](../../assets/covers/autonomous-studio.svg)

**Status:** in development · editorial checkpoint 15 December 2026

A separate AI studio experiment in discovering ideas, evaluating them, writing plans and building software in a sandbox.

## Why I started

Interesting ideas are abundant; reliably deciding which ones are worth building is another problem altogether.

## What the project does

The studio has documented live idea discovery and evaluation rounds, approval and planning flows, and a builder/verifier implementation for isolated software creation.

## Development journey and current status

The Builder V1 and Verifier V1 are implemented, with typecheck and dry-run evidence. Real sandboxed project build and end-to-end publishing acceptance are outstanding.

## Technologies and approach

TypeScript, model-agnostic AI routing, sandboxed execution and verification.

## What this project demonstrates

**AI-assisted development & sandboxing.** Separate ideation, evaluation, approval, planning, building and verification in a software creation workflow.

**Evidence:** Live idea/planning rounds; Builder V1 and Verifier V1 implementation, dry-run and typecheck reported. Real end-to-end publishing remains unaccepted.

**Key lesson:** Untrusted generated software belongs in an isolated execution environment, and verification must precede publication.

## What's next

Validate a real isolated build before claiming autonomous publication.

[Back to all creations](../../README.md)

## Engineering update — 25 December 2026

Provider/model routing, TypeScript, sandboxed builder/verifier and approval gates. Dry-run evidence exists; real end-to-end publishing acceptance remains outstanding.

[Read the full technical portfolio, including business relevance and future architecture](../../ENGINEERING.md).
