# ADR-003: Remove the old architecture ADRs

**Date:** 2026-11-29
**Author:** Osman Büyükpoyraz
**Milestone:** P1

## Context

Our repository had three older ADRs in the docs folder, written as traditional architecture decision records. They did not include the sections required by the course’s AI Decision Record template, such as Prompt, Rejected suggestion(s) and Verification. The README linked to them under docs/adr/, but the files were in docs/, so all three links were broken. Their numbers 0001 and 0002 were also the same as our new ADR-001 and ADR-002.

## Prompt

We asked Claude whether there were any ADRs in our repository and what they contained. Then we asked what we should do with the old files.

## Decision

We deleted the three old ADRs and kept only the new AI Decision Records in docs/adr/. We renamed the README section to “AI Decision Records (ADRs)” and changed the links so they point to the new files. The old files are still in the git history.

## Rejected suggestion(s)

Claude also suggested moving the old files to a docs/archive/ folder or keeping them where they were and only fixing the README links. We did not choose these options, because two sets of ADRs with the same numbers could confuse readers about which records are valid.

## Verification

We checked with the author of the old ADRs before deleting them. We also checked that every ADR link in the README points to a file in docs/adr/. We will verify that the links work on GitHub after pushing.

## What I learned

We learned that an AI Decision Record is different from a traditional architecture decision record: it must show the prompt, what we rejected from the AI and how we verified the result. We also learned that deleting a file from the repository does not remove it from the git history.
