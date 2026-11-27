# ADR 0002: Firebase Auth, Firestore Security Rules, and Secret Hygiene

## Status
Accepted

## Context
BookSwap uses Firebase Authentication and Cloud Firestore to store user sign-ins and textbook listings under `/books`. Open test-mode Firestore rules are not allowed for P1, and configuration files with keys such as `firebase_options.dart`, `google-services.json`, or `.env` must never be committed to Git.

## Decision
We enforce Firestore security rules so signed-in users can read `/books`, create listings with `ownerId == request.auth.uid`, and update or delete only their own documents. We also ignore secret files in `.gitignore` and rotate/restrict any key if it was ever exposed.

## Consequences
- Unauthenticated or unauthorized writes are rejected at the Firestore rules level.
- Secrets stay out of the repository and Git history.