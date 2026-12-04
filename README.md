# Instacart-Reorder-feature-teardown-and-analysis
Analysis of 3M+ Instacart orders to see how reorder behavior varies by time between orders, department, and order number, with product ideas for the reorder feature.


# Instacart Reorder Behavior Analysis

Does customer reorder behavior vary? And how can we use that to improve Instacart's reorder feature?

## Questions

- **Time:** Does waiting longer between orders change how much customers reorder?
- **Department:** Which products do customers reorder the most and the least?
- **Order number:** How does reordering change as a customer places more orders?

## What the data shows

- **Time between orders:** Timing alone is a weak reason to change the feature. The within-customer comparison better supports personalizing the feature by customer than using a general rule based on timing.
- **Department:** The reorder feature is most useful for staple categories rather than personal items. For low-reorder categories, the feature can focus on suggesting items rather than reordering the exact item.
- **Order number:** The reorder rate rises fastest in the first few orders. New customers reorder items far less than dedicated customers. A change that helps new customers find and re-add items early on could increase that, but it would need to be tested as a hypothesis, since this data cannot show why.

## Proposed changes to the feature

1. **Help new customers reorder items sooner.** Reorder rate is only 27.2% at order 2 and 38.6% at order 3, versus 80.8% at 30 or more orders. Add a "Buy it Again" row near the top of the home screen or the in-cart page on early orders. Metric: share of order 2 and 3 items that are reorders, with second-order rate as a secondary check. A/B test: randomly assign new customers to see the row or not. A secondary test compares suggestions based on generally reordered items with personalized ones.
2. **Treat item categories differently.** Dairy, produce, and beverages are reordered at about 65% or more, while personal care and pantry items are around 32% to 35%. Show staple categories as one-tap reorder shortcuts that match the previous order, and use lower-reorder categories for suggestions and discovery.
3. **Personalize by customer, not by timing.** The pooled gap by days since the last order was around 8 points, but within the same customer it was about 2 points. Tailor the reorder list to each customer's own habits. Metric: reorder-row click-through and items added per session. A/B test: compare a personalized list with a generic recent-items list.

## Limitations

- The data shows association, not causation. The patterns describe what customers did, not why. A product change might not produce the same differences, which is why the A/B tests above are suggested.
- The dataset covers Instacart orders from several years ago, so current behavior and the current "Buy Again" algorithm may differ.
- Later order numbers and the within-customer comparison only include customers who kept ordering, so rising reorder rates reflect those who stayed rather than how behavior changed.
- The "missing" and "other" departments are data labels, not real product categories.
- No outside validation was used to verify any of the numbers. The dataset's license and terms apply to the data.

## Files

- the analysis notebook: https://github.com/mcpemodmaker1/Instacart-Reorder-feature-teardown-and-analysis/blob/main/Instacart.ipynb
- the full teardown: https://github.com/mcpemodmaker1/Instacart-Reorder-feature-teardown-and-analysis/blob/main/instacard%20feature%20teardown.md
- Charts: https://colab.research.google.com/drive/1XdbMxcelZBeS19C2MBXmOE7PZRQy3VJz#scrollTo=MR2itbdEHIt4&fullscreenOutput=true
https://colab.research.google.com/drive/1XdbMxcelZBeS19C2MBXmOE7PZRQy3VJz#scrollTo=GSKe8ZEM4jeH&fullscreenOutput=true

## Data

[[Kaggle: Instacart Market Basket Analysis dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis)] 

## Notes
AI assistance was used for some analysis and coding aspects. I reviewed and ran all analysis and checked outputs. 
