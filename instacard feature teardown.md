**Does Customer reorder behavior vary? And how can we use that to improve Instacart’s reorder feature.** 

	**Time:** Does waiting longer between orders change how much customers reorder?  
	**Department:** Which products do customers reorder the most and the least?  
	**Order Number:** How does reordering change as a customer places more orders?

**Data Shows:** 

- **Time between orders:** Based on the analysis of results that focus on time; timing alone is a weak reason to change the feature. Instead within customer comparison shows better support for personalizing the feature by customer and is better than an over generalized rule set on timing.   
- **Department:** By the results shown of which department items are most reordered, the data suggests that the reorder feature is most useful for staple categories rather than personal items. For those low-reorder categories the feature can focus on suggestion items rather than reordering the exact item.   
- **Order Number:** This rise of reorder rate is fastest in the first few orders. New customers reorder items far less than dedicated customers. A change to the feature that helps new customers find and re-add items early on can help increase that. This would need to use a hypothesis to test as this data cannot show why. 

**Proposed Changes to Feature:** 

1. **Help new customers reorder items sooner**  
- **Problem**: Reorder rate is only 27.2% at order 2 and 38.6% at order 3 versus 80.8% at 30 or more orders  
- **Change**: On those early orders adding a “Buy it Again” row with the customers previous items near the top of the home screen or top of the in-cart page. These items can be a mix of ones generally most reordered as shown in the data and also ones that individual customers seem to order a lot of.   
- **Metric**: Share of order 2 and 3 items that are reorders, with second-order rate as a secondary check.   
- **A/B test:** Randomly assign new customers to see the new “Buy again” row and some to not. Compare the metrics of those two groups.  
- **Secondary A/B test:** Split a secondary “Buy again” user group to have the items suggested by generally known reorder items, or items that are personalized and see which have a stronger impact on reorder rate. 

2. **Treat item categories differently**  
- **Problem**: Diary, produce, and beverages are reordered at about 65% or more, while personal care and pantry items are around half that rate at 32% to 35%.   
- **Change**: Show the staple categories at the top of the page as one-tap reorder shortcuts. These need to be the easiest to add to cart and match the previous order (so item type, brand, amount, etc.). For lower reorder categories this area should focus on item suggestion and discovery. Those occasional personal items don't need reorder as frequently, but are more suitable for discovering similar items that can be new purchases instead of duplicate reorder. 

3. **Personalize by customer, not by timing**  
- **Problem**: The pooled gap (by days of the last order) was around 8 points but within the same customer it was a point gap of 2\. Individual customer habits might explain the difference.   
- **Change**: Tailor the reorder list and algorithm to match the customers own habits. This is like their usual items, rather than a rule based on how long it's been since their last order. The data showed timing was not the significant factor and so the feature change and behavior should focus on customer specific reorder pages.   
- **Metric**: Reorder-row click-through and items added per session. To see change in the gap when this tweak is added.   
- **A/B test:** Compare personalized list with a generic recent items list and see which ahs larger impact. 

**Limitations:** 

- The data showed association not causation. The patterns describe what customers did and not why they did them. A product change might not produce the same differences and is why A/B test with hypothesis shown above would be useful.   
- The dataset covers Instacard orders from several years ago so current behavior may have changed and the current app algorithm for “Buy Again” feature may differ as well.   
- Customer Mix: Later order numbers and within-customer comparison only included customers who kept ordering so rising reorder rates reflect those who stayed rather than how the behavior changed.   
- Data labels “missing” and “other” departments are not real product categories.   
- No outside validation was used to verify any of the numbers. The dataset’s license and terms apply to the data. 