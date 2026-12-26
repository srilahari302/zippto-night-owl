# Zippto Night Owl Analysis

End-to-end audit of Zippto's 16-week order data (3 Aug 2026 to 23 Nov 2026, IST) to evaluate whether 00:00–04:00 IST delivery burns cash or builds a profitable habit.

## Files
- `analysis.ipynb`: Data cleaning (UTC to IST conversion, city spelling cleanup, deduplication on `(order_id, status)`, test-order removal), Questions 1–12 queries/calculations, unit economics (M2), and Welch's t-test for the free-delivery experiment (M4).

## Headline Numbers (Since Launch: >= 28 Sep 2026 IST)
- **Delivered orders (all 16 weeks):** 316,981 (3,702 duplicates removed; 102,224 raw UTC rows)
- **Night order share:** 16.89% (29,343 / 173,726)
- **AOV:** Night ₹475.08 vs. Day ₹575.30
- **On-time %:** Night 80.31% vs. Day 66.58%
- **Contribution Margin / order:** Night −₹21.52 (+₹48.71 before ₹2,300/store-night fixed cost) vs. Day +₹97.17
- **Most negative night CM city:** Hyderabad (−₹52.14/order)
- **Night repeat rate:** 85.72%
- **Free-delivery experiment:** 0.7467 vs. 0.6501 night orders/user (+14.85% lift, p = 1.66e-10)