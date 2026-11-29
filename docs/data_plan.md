# Data plan · BookSwap (Team 07)

Our team has 4 members, so both AI tracks are deep:
- **Track A (own model):** a book condition classifier that works on photos.
- **Track B (generative AI):** book recognition from a cover photo and a price suggestion agent.

Buyer matching is not an AI feature; it uses simple filters (course, department, price).

## Track A: Condition classifier

**What does the AI predict?**
From photos of a used textbook, the model predicts its condition: Like New, Good or Fair
(the same three options as the "Condition" field in the app). The seller can change the
suggested value before publishing.

**Which data, from where, under which licence or consent?**
Photos of physical textbooks taken by team members: our own books and books lent by
friends who agree. We own the photos. No people appear in them. The class sensor dataset
is not used.

**How much data?**
Minimum 60 different books (180 photos); target 100 different books (300 photos).
Three photos per book (front cover, back cover, one inside page). The three condition
classes are balanced.

**What is the unit of the split?**
The book. All photos of one book are in the same fold (grouped 5-fold cross-validation by
book_id), so the model cannot recognise a book it has already seen.

**What are the labels?**
Like New: no visible marks. Good: light wear, no writing. Fair: writing or highlighting, or
a damaged cover. Two team members label each book separately using this guide; we resolve
disagreements together and report how often we agreed.

**What are the privacy risks?**
Names written inside books, hands or home backgrounds, and location data in photo files.
We photograph on a plain background, cover names, and remove EXIF metadata. Photos are
stored privately, never committed to git and never sent to free AI tools.

**Baseline and metric**
Baseline: always predict the most common class. Metric: macro-F1 (classes may be unbalanced)
and accuracy, reported as mean ± 95% confidence interval over the 5 folds. We will write a
model card. The model runs on the phone (TFLite).

## Track B: Book recognition and price suggestion

**What does the AI answer?**
1. From a cover photo, it returns the book's title, author, category and edition as
   structured JSON. The seller confirms or corrects these fields.
2. For a book and its condition, it suggests a second-hand price range with a short reason.
   It uses two tools: a book lookup (public book metadata such as Google Books) and a search
   of similar BookSwap listings in Firestore.

**Which data, from where, under which licence or consent?**
Public book metadata used under the provider's terms of service; listings in our own
Firestore (only title, edition, condition and price are given to the model, never e-mails
or user ids); cover photos taken by the team. The LLM is called through Firebase AI Logic,
and no API key is stored in the repository or the app.

**How much data?**
30 evaluation queries, plus 10 development queries. Each query is a cover photo of a real
textbook with known title, author and edition, plus a price question.

**What is the unit of the split?**
The query. The 10 development queries are used while we write the prompts. The 30
evaluation queries stay fixed, and their books are not used during prompt development,
so the pass rate is not inflated.

**What are the labels?**
For recognition: the true title, author and edition, taken from the book itself. For price:
an acceptable price range that the team defines from similar listings and the book's list
price.

**What are the privacy risks?**
Users' photos are sent to the LLM, so the app tells users this before they upload. Listing
text written by users could contain prompt injection, so we include a prompt-injection test.
A mock LLM gives a fallback answer so the app still works offline.

**Baseline and metric**
Book recognition and price suggestion are evaluated separately.
Recognition baseline: on-device text recognition plus a book lookup, without an LLM. Price
baseline: a fixed rule (a percentage of the list price that depends on condition). Metrics:
exact-match rate for title and author, pass rate on the evaluation set, the share of price
suggestions that fall inside the acceptable range, and the prompt-injection test result.
