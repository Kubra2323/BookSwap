# ADR-001: Keep the deployed Firestore security rules in the repository

**Date:** 2026-11-29
**Author:** Osman Büyükpoyraz
**Milestone:** P1

## Context

Our Firestore security rules were already configured in Firebase Console, but we did not have a rules file in our repository. We needed to add the existing rules so they could also be reviewed from GitHub.

## Prompt

We asked Claude about the standard file name for Firestore security rules and wanted to understand what each of our existing rules allows.

## Decision

We added firestore.rules to the repository, keeping the rules the same as the ones currently deployed in Firebase.

The rules allow signed-in users to read books, create listings with their own ownerId, and update or delete their own listings. Users can also read and write only their own user documents.

## Rejected suggestion(s)

Claude pointed out that a listing owner could change the ownerId during an update and suggested checking that the new ownerId stays the same as the existing one.

We did not apply this change in P1 because we wanted the repository file to match the deployed rules. We noted it as a security improvement for P2, where we can update the rules and test them before deploying.

## Verification

We compared the repository file with the rules in Firebase Console. We also checked that addBook in lib/providers/book_provider.dart sets ownerId to the current user’s uid when creating a listing.

## What I learned

We learned that resource.data refers to the existing document, while request.resource.data refers to the data being submitted. This difference matters when checking update permissions.
