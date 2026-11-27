# ADR 0001: Navigation with go_router and State Management with Provider

## Status
Accepted

## Context
BookSwap is a Flutter mobile app for university students to buy and sell second-hand textbooks. For the P1 skeleton, we need clear screen navigation across sign-in, the book listing feed, adding a listing, and viewing book details, along with predictable state management that all team members can follow easily.

## Decision
We use `go_router` for route navigation and `Provider` (`ChangeNotifier`) for managing auth state, loading/error states, and textbook listings.

## Consequences
- Routes and auth redirect checks stay in one centralized router setup.
- `Provider` keeps state updates straightforward without heavy boilerplate at the skeleton stage.