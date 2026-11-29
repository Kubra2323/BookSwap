# ADR-002: Choose two deep AI tracks and write the data plan

**Date:** 2026-11-29
**Author:** Osman Büyükpoyraz
**Milestone:** P1

## Context

Together with P1, we had to describe our deep AI track(s) in the README and add docs/data_plan.md. Our team has 4 members, and the project brief requires teams of 4 to do both tracks deep: Track A (own model) and Track B (generative AI). Our team had already proposed an AI flow: the seller uploads a photo of a book, the app recognises the book, estimates its second-hand price, classifies its condition and matches it with a buyer.

## Prompt

We showed Claude our team’s AI idea and asked whether using AI this way is enough for the project requirements. Then we asked it to draft docs/data_plan.md, answering the questions from the course announcement.

## Decision

Track A (own model): a classifier that predicts the condition of a book (Like New, Good or Fair) from photos, running on the phone.

Track B (generative AI): book recognition from a cover photo (title, author, category, edition) and a price suggestion agent with two tools, a book lookup and a search of similar BookSwap listings.

Buyer matching stays a normal feature based on filters, not an AI feature.

For Track A, we decided to collect photos of at least 60 different books, with a target of 100 books and three photos per book. The data will be split by book using grouped 5-fold cross-validation.

For Track B, we will use 10 development queries and keep them separate from 30 evaluation queries. The evaluation queries will not be used while developing the prompts.

## Rejected suggestion(s)

Claude first suggested one deep track, one light track and an extra feature. When we checked the team size table in the project brief again, we saw that this is the rule for teams of 3. Teams of 4 must do both tracks deep, so we did not follow this suggestion.

Claude’s data plan draft also asked for at least 100 books and at least 5 random seeds. We changed the book requirement to a minimum of 60 and a target of 100, so we do not promise data we may not be able to collect. We also decided to start with grouped 5-fold cross-validation instead of repeating the experiments with 5 different random seeds.

## Verification

We checked the team size table in the project brief and compared the data plan with the questions in the course announcement. We also checked that the condition classes in the data plan are the same as the options in lib/screens/add_book_screen.dart.

## What I learned

We learned that the split must be done by book, not by photo. If photos of the same book are in both the training and the test set, the model can recognise the book instead of its condition, and the results look better than they are. For the same reason, the evaluation queries must not be used while we develop the prompts.
