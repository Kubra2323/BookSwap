# ADR 0003: AI Role in BookSwap and AI Usage in Development

## Status
Accepted

## Context
Our BookSwap proposal plans to use AI to read textbook details from cover photos and explain price comparisons based on book databases and similar listings, while team members also use AI tools during coding and documentation.

## Decision
In the app, AI-assisted book metadata and price suggestions will act as aids that sellers review and confirm before publishing rather than unreviewed automatic posts. During development, we use AI tools only as drafting/coding aids, manually verify code and tests, and never paste personal user data or secrets into external AI tools.

## Consequences
- Users stay in control of listing accuracy and asking prices even if an AI suggestion is noisy.
- Team members keep ownership of the codebase, tests, and CI checks.