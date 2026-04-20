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

## Verification Steps

Run all 4 checks for every product that passes Phase 2. Run them in order. Record pass or fail for each.

---

### Check 1 — AliExpress Supplier

1. Navigate to `https://www.aliexpress.com`
2. Search for the product by name and keywords
3. Look for a listing that matches the product (same item, not just similar category)

**Pass:** Matching supplier found. Note the unit price and calculate estimated margin:
- Estimated margin = $59.99 (midpoint selling price) − AliExpress unit price − estimated shipping

**Fail:** No matching supplier found after a thorough search.

---

### Check 2 — Google Brand Check

1. Search Google for: `[product name] official site` and `[product name] brand`
2. Review the top 3 organic results (ignore ads)

**Pass:** No official brand `.com`, no trademarked brand page, and no well-known retailer selling it exclusively in the top 3 results.

**Fail:** Top 3 results include an official brand website, a trademarked brand page, or a major retailer that exclusively stocks this as a branded product.

---

### Check 3 — USPTO Trademark Search

1. Navigate to `https://tmsearch.uspto.gov/search/search-information`
2. Search for the product name and brand name
3. Look for any **live/active** trademark registrations

**Pass:** No active trademark found for the product or brand name.

**Fail:** An active trademark exists. Note the trademark owner and registration number.

---

### Check 4 — Amazon Price & Saturation Check

1. Navigate to `https://www.amazon.com`
2. Search for the product by keywords
3. Identify the **top organic (non-sponsored) result** — this is the benchmark listing

**Price check:**
- If the top listing price is **≤ $69.99**: Pass — you can sell at $79.99 and still be $10+ above Amazon.
- If the top listing price is **> $69.99**: Fail — cannot stay within your $49.99–$79.99 AOV and beat Amazon by $10–$20.

**Saturation check:**
- If the top listing has **≥ 10,000 reviews**: Flag as **Saturated** — recommend skipping even if price passes.
- If under 10,000 reviews: Pass.

Note the Amazon price and review count in the summary card regardless of outcome.

---

## Output Format

After completing all 4 verification checks for a product, display this summary card in the terminal:

```
Product: [Product Name]
Category: [Kalodata Category]
Revenue (7d): $XX,XXX
Qualitative Scores: Evergreen: [H/M/L] | Problem-solving: [H/M/L] | Shipping: [H/M/L]
─────────────────────────────────────────────────────────────
[✅/❌] AliExpress: [Found — $XX.XX/unit (est. margin: $XX–$XX)] OR [Not found]
[✅/❌] Google Brand Check: [No dominant brand found] OR [Brand found: X]
[✅/❌] USPTO: [No active trademark] OR [Active trademark: X (owner: Y)]
[✅/❌] Amazon: [Closest listing ~$XX.XX (~X,XXX reviews) — selling at $XX.XX gives $XX above Amazon] OR [Price too close / Saturated]
─────────────────────────────────────────────────────────────
VERDICT: [Proceed to evaluation] OR [Skip — reason]
```

**Verdict logic:**
- All 4 checks pass → `Proceed to evaluation`
- Any check fails → `Skip — [specific reason]`
- Amazon reviews ≥ 10,000 → `Skip — Saturated market (X,XXX reviews on top listing)`

---

## Saving Results

After displaying each summary card, append it to a dated results file. The file path is:

results/results-YYYY-MM-DD.md

Use today's date. If the file already exists, append — do not overwrite.

At the top of the file (only if creating it fresh today), write:

# Kalodata Research Results — YYYY-MM-DD

---

Then append each summary card in full, followed by a blank line.

At the end of the session, tell the user: "Session complete. Results saved to `results/results-YYYY-MM-DD.md`. [N] products evaluated, [X] passed verification."

---
