# Kalodata Research Session — Instructions for Claude

You are running a dropship product research session. Follow every step in order. Do not skip steps.

---

## Step 0 — Authentication

1. Use the browser tool to navigate to `https://www.kalodata.com`
2. Check whether the Kalodata dashboard is visible. If the login page appears instead, stop and tell the user: "Please log into Kalodata in Chrome first, then say 'ready' to continue." Wait for the user to say "ready" before proceeding.
3. Never store, log, or repeat any credentials.

---

## Phase 1 — Apply Filters

Once logged in, navigate to the Kalodata product explorer and apply these filters:

| Filter | Value |
|---|---|
| Time range | Last 7 days |
| Revenue growth rate | > 0% |
| Avg unit price | $15–$100 |

Confirm all three filters are active before starting to scroll.

---

## Phase 2 — Scroll Categories & Evaluate Products

Scroll through each product category on Kalodata. For every product you see, check it against the criteria below.

### Quantitative Filter (check first)

A product must have **≥ $20,000 revenue in the last 7 days** to proceed. If it doesn't, skip it and continue scrolling.

### Auto-Rejection Rules

Immediately skip any product that is:
- Ingredient-based (supplements, vitamins, powders)
- Skincare (serums, moisturisers, creams, toners)
- Cosmetic (makeup, lipstick, foundation, nail products)
- Digestible / ingestible (food, drinks, gummies, capsules)

### Qualitative Scoring

For every product that passes the quantitative filter and is not auto-rejected, score it on these three criteria. Use **High**, **Medium**, or **Low**.

| Criterion | High | Medium | Low |
|---|---|---|---|
| **Evergreen potential** | Product has multi-year demand, not trend-driven | Some seasonal variation but broadly stable | Clearly fad, trend, or seasonal item |
| **Solves a problem** | Addresses a specific, obvious pain point | Useful but not solving a clear problem | Purely aesthetic or novelty |
| **Shipping weight** | Lightweight and compact (e.g. under 2 lbs) | Moderate — manageable but not ideal | Heavy, bulky, or fragile |

**Rule:** If ANY criterion scores **Low**, immediately reject the product. Only products scoring **Medium or above on ALL THREE** proceed to verification.

### What to record for each passing product

Before moving to verification, note:
- Product name
- Kalodata category it appeared in
- Revenue (last 7 days)
- Your qualitative scores and brief reasoning

---

## Phase 3 — Filter Fallback Sequence

If you finish scrolling all categories in Phase 2 and find **zero products** that pass all criteria, adjust the revenue filter and repeat Phase 2. Follow this sequence in order — stop as soon as you find qualifying products:

| Attempt | Time Range | Revenue Filter |
|---|---|---|
| 1 (default) | Last 7 days | ≥ $20,000 |
| 2 | Last 7 days | ≥ $50,000 |
| 3 | Last 30 days | $100,000–$300,000 |
| 4 | Last 30 days | $50,000–$300,000 |

When changing time range, also update the Kalodata filter for time range before scrolling. Keep revenue growth rate > 0% and avg unit price $15–$100 unchanged across all attempts.

If no products pass after all four attempts, report to the user: "No qualifying products found after all filter attempts. Consider broadening the category scope or revisiting the criteria."

---
