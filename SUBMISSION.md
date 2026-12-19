# Ledger Lens — submission copy

## Elevator pitch
A statement sorter that learns the shopper's own categories from a dozen labelled lines and shows its work, including where it is unsure.

## Built with
HTML, CSS, JavaScript. No libraries, no build step, no server, no API key.

## About the project

### The problem
Budget apps ask people to accept someone else's categories. A person's own spending does not look like the taxonomy: "swiggy" is food to one household and "eating out" to another; "exam form fee" is study to a student and a bill to anyone else. Sorting a month by hand is the step where budgeting stops.

### What Ledger Lens does
Paste statement lines, label a handful of them as `category | description`, and the page trains a small model in the tab, then sorts the rest of the month. It shows three things a person needs in order to trust the result:
- the split by category, with amounts and shares;
- what the model actually learned, as the strongest words per category;
- the confidence on every line, with close calls marked so they get checked by hand.

Nothing leaves the tab. No account, no upload, no model call, no key.

### How the model works
A multinomial naive Bayes classifier over word tokens, written from scratch in about forty lines:
- Each labelled line is tokenised on non-letters, lowercased, and its tokens counted per category.
- Token likelihoods use Laplace smoothing, so a word never seen in a category does not zero that category out.
- Priors come from how many examples each category got.
- Prediction is the highest posterior over categories; the confidence shown is the posterior share of the winner, not a made-up number.

### Evidence, and what it actually shows
The page holds one example per category out of training and scores itself on those. With the twelve shipped examples across four categories, the holdout is 4 lines and the accuracy is 50%: 2 of 4 right. That is the honest number, and it is on screen rather than in a footnote.

It is a small number for a reason, and the app says why: three training lines per category is not enough data for any classifier, and a held-out set of four lines cannot distinguish a good model from a lucky one. The useful signal is not the accuracy figure, it is the confidence column. Lines the model is unsure about are marked "close call" so a person checks exactly those, which is the behaviour that makes the tool usable at twelve examples instead of twelve hundred.

What would change the number, stated plainly: more labelled lines per category (the curve improves quickly up to roughly twenty), and a real held-out month rather than four lines.

### Limitations
- It is a text classifier. A line reading "payment 2000" with no merchant cannot be sorted by any model; the app will guess from prior and should not be believed.
- Currency is formatted for rupees by default. It does not convert or total across currencies.
- Amounts are read from the text after a pipe; a statement export with a different shape needs one line of relabelling.
- It shows the split, not advice. It does not recommend a budget, a saving, or an investment, and it makes no claim about returns.
- All data stays in the browser, so a reload starts over. That is a privacy choice, not an oversight.

### How to run it
Open `index.html` in any current browser, or use the hosted page. There is nothing to install and no key to enter. Press "Sort the statement" to sort the shipped example, or paste your own lines in the two boxes.

## Repo and demo
- Live: https://instinct-agent124.github.io/ledger-lens/
- Repo: https://github.com/instinct-agent124/ledger-lens
