# BookSwap

COMP 205 term project – BookSwap: second-hand textbooks with an AI price guide.

## Features (P1)
- Authentication flow with Firebase Auth (`login_screen.dart`)
- Textbook listings feed (`home_screen.dart`) backed by Cloud Firestore (`/books`)
- Create textbook listing form (`add_book_screen.dart`)
- Book details view (`book_detail_screen.dart`)
- Navigation with `go_router` and state management with `Provider`

## Architecture Decision Records (ADRs)
- `docs/adr/0001-navigation-and-state-management.md`
- `docs/adr/0002-firebase-auth-firestore-and-secret-hygiene.md`
- `docs/adr/0003-ai-role-and-development-workflow.md`

## Team Members
- Osman Büyükpoyraz
- Kübra Ercan
- Zeynep Yalçın
- Elif Sena Yiğit

## Running Locally
1. Install dependencies: `flutter pub get`
2. Configure Firebase (`lib/firebase_options.dart`)
3. Run the app: `flutter run`