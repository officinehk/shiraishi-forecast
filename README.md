# Google Ads booking forecast · Ginza Diamond Shiraishi

A one-page, interactive forecast that goes with Officine's Google Ads proposal for Ginza Diamond Shiraishi (Hong Kong). Move the monthly ad budget and the booking rate to see the clicks, bookings, cost per booking and cost of the next booking that Google Ads is expected to bring. The numbers match the proposal deck.

- Everything is in `index.html` (HTML, CSS and vanilla JavaScript). There's no build step, framework or backend. Outside requests: the Geist and Noto Sans TC fonts from Google Fonts, and Officine's Google Tag Manager container (`GTM-MGLJ5FMV`) in the `<head>`. What GTM tracks is set in the GTM container, not in this file.
- To open a preset scenario, add it to the URL hash, e.g. `index.html#budget=26000&rate=3` (rate is in %). The slider runs HK$20,000–50,000; budgets below HK$20,000 turn on the smaller-budgets range (from HK$5,000) on their own, or add `&wide=1`.
- Add `?test` to the URL (e.g. `index.html?test#budget=20000`) to show the self-check table. This checks the page against the deck's expected values. The same checks run on every load and write to the browser console.

## Where the numbers come from

| What | Source |
|---|---|
| Clicks and cost per budget (`GOOGLE_CURVE`) | Google Ads Keyword Planner, run 3 December 2026. Hong Kong, all languages, Google Search, forecast for 1–31 January 2027, manual CPC, 14 core bridal keywords. One point per max-CPC setting (HK$5.50 → HK$200). |
| Clicks between points | Straight line between the two nearest points. Below the first point, clicks scale from zero. Above the last point (HK$50,754), clicks stay at 1,758 because the core keywords are maxed out. |
| Booking rate (`DEFAULT_BOOKING_RATE`, 3%; range 2–4%) | Officine's estimate. It assumes the fixes in the proposal: ads link to the site's own booking form, tracking is cleaned up, and landing pages are better. The "Today's site 0.3%" preset reflects the site's current ~0.2–0.3% lead rate. |
| Keywords table | Google Keyword Planner, Hong Kong, November 2025 – October 2026 averages. |
| Officine fee | HK$5,000 a month up to HK$50,000 of ad spend; 10% of spend above that. Set-up fee (waived on 6 months, HK$8,000 on 3 months) is shown as a note only. |

The page doesn't show Keyword Planner's own "conversions" figure, because it came from a different account's settings.

Calculations: `bookings = clicks × rate`, `cost per booking = budget ÷ bookings`, `all-in = (budget + fee) ÷ bookings`. "Next booking costs" is the extra budget divided by the extra bookings for a HK$2,000 step. The card turns orange with "Extra bookings are getting expensive" only above the best-value range (`BEST_VALUE_MAX`, HK$38,000); inside HK$20,000–38,000 (`BEST_VALUE_MIN`–`BEST_VALUE_MAX`) it shows "Within the best-value range". The same two constants draw the chart's yellow band.

## Updating the data

All inputs are named constants at the top of the `<script>` in `index.html`:

1. **`GOOGLE_CURVE`**: replace the `[monthly cost HK$, monthly clicks]` rows with the new forecast, or with real account data once Officine has access to Shiraishi's Google Ads account. Keep the rows sorted by cost. Update the comment above it with the source and date.
2. **`DEFAULT_BOOKING_RATE`** (and `RANGE_LOW_RATE` / `RANGE_HIGH_RATE`, `RATE_PRESETS`): set these from the real booking rate after month one, and update the comment.
3. **`KEYWORDS`**: the keyword table rows.
4. Fees: `FEE_FLAT`, `FEE_THRESHOLD`, `FEE_PERCENT_ABOVE`.
5. If the curve changes, update the expected values in `selfCheck()` (they come from the proposal deck), then open `index.html?test` and check every row passes.

## Hosting

Served by GitHub Pages from the repository root (Settings → Pages → Deploy from a branch → `main` / root).
