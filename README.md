# Field Notes // Daily Dispatch

Public archive of Field Notes dispatches: https://fieldnotesdesk1776.github.io

## Adding a dispatch
1. Make a folder `dispatches/<NNN>-<short-slug>/` (e.g. `dispatches/093-checks-and-balances/`).
2. Put the poster in it as `card.png` (carousels: `card-1.png`, `card-2.png`, ...) plus a 540x675 `thumb.jpg`.
3. Copy `dispatches/welcome/index.html` into it and fill in title, date, caption and receipts.
4. Add a new `<li>` at the top of the LATEST DISPATCHES list in `index.html`, and delete the last one so the list stays at 10.
5. Add the same `<li>` (with `../dispatches/` paths) at the top of the current month in `archive/index.html`, which lists everything.

Stable image URL pattern (used by the scheduler to pull images):
`https://fieldnotesdesk1776.github.io/dispatches/<NNN>-<slug>/card.png`

## Page structure (dispatch page)
`.top` + `.band` (dark header with h1), poster, then each section as an `h2` bar followed by a `div.box` (caption) or `ol.receipts` (receipts list).
