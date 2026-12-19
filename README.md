# Ledger Lens

A statement sorter that learns your own categories from a dozen labelled lines and shows its work, including where it is unsure.

Paste statement lines, label a few as `category | description`, and the page trains a small model in the tab, sorts the rest of the month, and shows the split, the words each category learned, and the confidence on every line.

Nothing leaves the tab. No account, no upload, no model call, no key.

## Run it

Open `index.html` in any current browser. There is nothing to install.

## How it works

Multinomial naive Bayes over word tokens, written from scratch:

- tokenise each labelled line on non-letters, lowercase, count tokens per category;
- Laplace smoothing so an unseen word never zeroes a category;
- priors from the number of examples per category;
- the confidence shown is the winner's posterior share, not an invented number.

One example per category is held out of training and scored, so the accuracy on screen is measured rather than claimed. With the twelve shipped examples the holdout is four lines and the accuracy is 50%, which the page states plainly along with why: three training lines per category is not enough data for any classifier, and the confidence column is what makes the tool usable at that size. Close calls are marked so a person checks exactly those.

## Limits

- Text only: a line with no merchant ("payment 2000") cannot be sorted honestly.
- Amounts are read after a pipe, in rupees by default. No currency conversion.
- It shows a split, not advice. No budget or investment recommendation, and no claim about returns.
- Data lives in the tab, so a reload starts over.

## Files

- `index.html` — the whole app: interface, model, holdout scoring, table.
- `SUBMISSION.md` — the write-up used for the hackathon entry.

MIT licensed. See `LICENSE`.
