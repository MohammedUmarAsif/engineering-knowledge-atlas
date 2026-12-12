# Choose a learning path

Start with a small problem you can check by hand. The seven AI engineering modules are available now. The other paths are outlines with starting exercises.

## First exercises

Imagine a shop received three orders for 2, 3 and 5 items. Work on paper first.

1. **Data.** Give each order an ID. Add the counts to get 10. Duplicate the second row. Why does the total become 13? Decide how to distinguish a repeated record from a second purchase.
2. **Programming.** Follow the [Python introduction](https://docs.python.org/3/tutorial/introduction.html). Store the counts in a list and calculate the total. Add a missing count. Write down when you would stop and ask for corrected data.
3. **Probability and vectors.** Treat the counts as three coordinates. Divide each by 10 to get the shares 0.2, 0.3 and 0.5. What is the chance that a randomly selected item came from order three? How does that differ from selecting an order uniformly?
4. **Databases.** Try the [SQLite introduction](https://www.sqlite.org/quickstart.html). Store one row per order and make the ID unique. Attempt to insert a duplicate and explain the result.
5. **Web requests.** Read the [HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview). Sketch a request for an order and the response for an unknown ID.

## Pick a direction

- **[AI engineering](pathways/01-ai-native-developer/README.md)** · Start with [tokens and context](knowledge/ai-engineering/01-foundations/tokens-and-context.md). Estimate how much text a request can carry and check your assumptions.
- **[Full-stack engineering](pathways/02-full-stack-engineer/README.md)** · Draw the path from an order form to a database. Decide where to prevent duplicates if a user submits twice.
- **[Game development](pathways/03-game-development/README.md)** · Draw a five-square board. Move a counter one square per input and define what happens at each edge. Replay the same inputs twice.
- **[Game AI research](pathways/04-game-ai-research/README.md)** · On that board, compare random movement with always moving toward a goal. Fix the start positions, cap the number of moves and record failures as well as successful runs.

## Check your understanding

Explain the mechanism, predict a failure, test it and record the result. If you can reproduce it, change one assumption. If you cannot, return to the smallest example that still confuses you.

[Open the Atlas](README.md) · [Browse the AI lessons](CURRENT-FOCUS.md)
