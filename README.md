# Topchic NN salon wholesale - landing page concept

A one-page concept for selling Goldwell Topchic NN permanent hair color (5NN, 6NN, 7NN and 8NN, 250 g cans) to hair salons, built around a low price per can.

This is a theoretical proposal for review. Prices, offer terms and the quote form are placeholders, and the page shows a "concept preview" bar at the top.

## What's on the page

- The four shades with product photos, shade levels and names
- The offer: side-by-side quote against the salon's current price, batch-code photos before payment, genuine-or-refund and arrives-safe guarantees, a founding-salon price lock and a free-shipping deadline
- A savings calculator: yearly spend and color cost per root touch-up
- Product facts and Goldwell's grey-coverage mixing guide
- A 3-step ordering process
- A quote request form
- FAQs and a footer stating the seller is independent of Goldwell

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page in one file, with the font and images built in |
| `.nojekyll` | Tells GitHub Pages to publish the page as it is, without processing it |
| `README.md` | This description |

## Publishing on GitHub Pages

1. Create a public repository and upload `index.html` and `.nojekyll` (Add file > Upload files > Commit changes).
2. Go to Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
3. The page appears at `https://<your-username>.github.io/<repository-name>/` within about 10 minutes.

## Settings

All settings are in the `CONFIG` block near the bottom of `index.html`:

- `demo` - `true` shows the concept-preview bar and a demo message when the form is sent; set `false` for a live version
- `prices` - a number per shade, or `null` to show "Price on quote"; once set, the calculator also shows the yearly saving
- `minimumOrder` - optional minimum-order line
- `email` or `formEndpoint` - where quote requests go in a live version
- `offer` - offer name, founding spots and spots left, price-lock months, quote turnaround, free-shipping deadline and ship time

## Notes

Goldwell and Topchic are trademarks of Kao Germany GmbH. The concept describes an independent supplier that is not affiliated with Goldwell or Kao.
