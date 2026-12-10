# DD Colour Supply - Goldwell Topchic NN landing page concept

A one-page concept for selling sealed Goldwell Topchic NN permanent hair color (5NN, 6NN, 7NN and 8NN, 250 g cans) to hair salons by the case of 15, with tiered case pricing from $32.00 down to $27.00 per can.

This is a theoretical proposal for review. The order form does not send anything yet, and the page shows a "concept preview" bar at the top.

## What's on the page

- The four shades with product photos, shade levels and names
- Case pricing in four tiers: 1 case at $32.00, 2 cases at $31.00, 3 cases at $29.00 and 5+ cases at $27.00 per can (15 cans per case, shipping included, no sales tax added)
- Half-back guarantee (50% refund, salon keeps the cans) and arrives-safe guarantee
- A comparison with the lowest online retail prices found on 9 December 2026, per shade and per order size
- A savings calculator comparing the salon's current price with each tier
- Product facts and Goldwell's grey-coverage mixing guide
- Ordering steps: PayPal invoice, ships next business day by UPS Ground, 3-4 business days delivery
- An order request form with a live total, shade counter and a nudge to the next tier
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
- `businessName`, `email`, `phone`, `address` - shown in the header and footer (empty values are hidden)
- `email` or `formEndpoint` - where order requests go in a live version
- `caseSize` - cans per case
- `mixShades` - whether shades can be mixed within a case
- `tiers` - cases, price per can, label and perks for each tier; the last tier applies to that many cases or more
- `retail` - the online prices used in the comparison section and the date they were checked
- `carrier`, `transit` - shipping details shown on the page

## Notes

Goldwell and Topchic are trademarks of Kao Germany GmbH. DD Colour Supply is presented as an independent supplier that is not affiliated with Goldwell or Kao.
