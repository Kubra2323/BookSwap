# BookSwap

COMP 205 term project – BookSwap: second-hand textbooks with an AI price guide.

## Features (P1)
- Authentication flow with Firebase Auth (`login_screen.dart`)
- Textbook listings feed (`home_screen.dart`) backed by Cloud Firestore (`/books`)
- Create textbook listing form (`add_book_screen.dart`)
- Book details view (`book_detail_screen.dart`)
- Navigation with `go_router` and state management with `Provider`

## AI tracks
Our team has 4 members, so both tracks are deep (see `docs/data_plan.md`):
- **Deep track A (own model):** condition classifier (Like New / Good / Fair) from photos of the book, running on the phone.
- **Deep track B (generative AI):** book recognition from a cover photo (structured JSON), plus a price suggestion agent with two tools: book lookup and search of similar listings.

## AI Decision Records (ADRs)
- [ADR-001: Keep the deployed Firestore security rules in the repository](docs/adr/0001-firestore-security-rules.md)
- [ADR-002: Choose two deep AI tracks and write the data plan](docs/adr/0002-ai-tracks-and-data-plan.md)
- [ADR-003: Remove the old architecture ADRs](docs/adr/0003-remove-old-adrs.md)

## Team Members
- Osman Büyükpoyraz
- Kübra Ercan
- Zeynep Yalçın
- Elif Sena Yiğit

## Running Locally
1. Install dependencies: `flutter pub get`
2. Configure Firebase (`lib/firebase_options.dart`)
3. Run the app: `flutter run`