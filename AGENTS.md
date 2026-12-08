# AGENTS.md

## Cursor Cloud specific instructions

**Product focus:** Prefer **ShopFlow** unless the user asks about TradePro. ShopFlow is a **2-person mobile mechanic** job board for **Antonio & Anthony** (not a multi-tech shop floor). Tabs: Jobs / History. No Tools tab. No Crew tab.

**Live hosting:** GitHub Pages from `main` → `https://2xywzwvwvq-a11y.github.io/Shopflow-/shopflow.html` (root `/` redirects via `index.html`). Phone home-screen icons keep working after updates as long as this URL stays the same.

This repo is two independent **client-only** HTML apps (no package manager, backend, database, lint, tests, or build step):

| App | Path | URL when serving repo root |
|-----|------|----------------------------|
| ShopFlow | `shopflow.html` (+ `index.html` redirect) | `http://127.0.0.1:8080/shopflow.html` |
| TradePro | `TradePro` (no `.html` extension) | Prefer `http://127.0.0.1:8080/TradePro.html` after linking (see below) |

### Run locally

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Data persists in browser `localStorage` (`shopflow_data`, `tp_s`).

### TradePro MIME gotcha

`TradePro` has no `.html` extension. `python3 -m http.server` may serve it as `application/octet-stream`, so Chrome downloads the file instead of rendering it. Session workaround (do not commit unless product owners want a rename):

```bash
ln -sfn TradePro TradePro.html
```

Then open `/TradePro.html`. Alternatively use a static server that sets HTML content-type by sniffing, or rename the file to `TradePro.html` in a product PR.

### Lint / test / build

None exist in this repository. Manual browser checks are the verification path.

### Versions

The number in Settings comes from `<meta name="shopflow-version">` in
`shopflow.html`. **Bump it by hand when a deploy ships a visible change**, and
add the row here so the numbering stays honest.

| Version | What shipped |
|---------|--------------|
| v1.0 | Shared board with email sign-in; both phones see the same jobs |
| v1.1 | Job cards: price, Call and Text, delete mistaken jobs, per-job details |
| v1.2 | Quieter board, + Job in the header, full-bleed S home-screen icon |
| v1.3 | Assign both techs to one job; Call/Maps split onto the card |
| v1.4 | Tap a compact card to open the full report; price in Details |
| v1.5 | One schedule list; Complete confirms first; finished jobs in History |
| v1.6 | Board grouped by day with no per-day counts |
| v1.7 | Paid tracking, weekly totals, week arrows in History, Check for update |
| v1.8 | Version number in Settings instead of a date stamp |
| v1.9 | History jobs can be edited; Delete moved behind Select job |
| v2.0 | A week's money follows the week the job was finished, not the day it was paid |
| v2.1 | The board stops moving behind an open card, and a stray drag no longer closes it |
| v2.2 | Cancel and the backdrop ask before throwing away an unsaved job edit |
| v2.3 | History cards say which day the money came in, and a paid job's date can be corrected |
| v2.4 | Search History by customer or vehicle to see every job and a total, across all weeks |
| v2.5 | An "Already finished?" date on New Job files a past job into History on the day it was done |
| v2.6 | A History job's finished date can be corrected, and it moves to the right week |
| v2.7 | "Paid on" on New Job adds backfilled work as already collected, in one save |
| v2.8 | A Santa hat appears on the logo each December, and takes itself off in January |
| v2.9 | Home-screen icon redrawn from the header logo, so the app and the phone icon finally match |
| v2.10 | Long names and pasted links wrap inside a card instead of running over the price; Price is typed so any amount works; Select job moves Restore, Cancel and Delete to a bar at the bottom |

`<meta name="shopflow-build">` stays as a date stamp. It decides whether a newer
deploy exists; the `shopflow-version` number is what people read.

### Hello-world checks

**ShopFlow** — the five that catch real breakage fastest:

1. **Add + complete:** + Job with who/price → open it → Complete → it moves to History, Undo puts it back.
2. **Backfill:** + Job → More → set *Already finished?* → Save. It must land in History under that day, **not** on the board. Repeat with *Paid on* filled and check the week reads "1 of 1 paid".
3. **Correct a date:** open a History job → Edit → change *Finished on* → Save. It moves to the week that date belongs to; totals follow.
4. **Search:** type a name on History. Header says "N jobs for …", the total matches the cards shown, and it reaches jobs from months back. Clear returns the week view.
5. **Sheets don't misbehave:** with a job card open, the list behind must not scroll. Type in Edit, tap the backdrop → "Throw away your changes?" → Cancel keeps your typing.

**TradePro:** BUY market order (click a quote row to set symbol, set qty, Place Buy Order); confirm position + funds change.
