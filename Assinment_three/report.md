# Assignment 3: Network, Action & Location Analytics

**Business:** NorthStar Coffee  
**Project:** Network, Action and Location Analytics  

## 1. Introduction

The purpose of this analysis is to understand NorthStar Coffee's customer engagement, mobile app performance, and geographic opportunities. The analysis uses social media comments, app session data, search volume, and provincial population data.

The main objectives are:

- Identify important customers and communities in the social media network.
- Evaluate mobile app conversion rates and crash rates across app versions.
- Estimate potential lost orders and revenue associated with app version 5.0.0.
- Compare customer activity and conversion performance across Canadian provinces.
- Identify opportunities to improve customer engagement and sales.

## 2. Social Network Analysis

### 2.1 Data Preparation

Before building the network, duplicate user-post combinations were removed to prevent the same user and post pair from being counted more than once.

NorthStar Coffee's own account was excluded from the customer network because the analysis focuses on relationships between customers rather than the brand's own activity.

The brand account had **168 comments** in the dataset.

A weighted co-commenter network was created. Customers were connected when they commented on the same post. The edge weight represents how many posts two customers shared.

### 2.2 Network Threshold Comparison

Three minimum edge-weight thresholds were tested.

| Minimum weight | Nodes | Edges | Density | Connected components |
|---|---:|---:|---:|---:|
| 1 | 706 | 17,655 | 0.07094 | 1 |
| 2 | 585 | 3,789 | 0.02218 | 2 |
| 3 | 353 | 1,004 | 0.01616 | 4 |

A minimum weight of **2** was selected. This removes weaker connections where two customers shared only one post, while keeping most of the main customer network.

The largest connected component contains **582 customers**, representing approximately **99.49%** of the network after applying this threshold. Its diameter is 11.

### 2.3 Important Customers

The top customers by degree were:

| Customer | Degree |
|---|---:|
| beanscene_ottawa | 137 |
| thegrindreview | 113 |
| yvr_pourover | 102 |
| maplebrewmom | 97 |
| kai_fox | 75 |

Degree measures how many direct connections a customer has.

The top customers by betweenness centrality were:

| Customer | Betweenness |
|---|---:|
| java_jules_ca | 0.5639 |
| yvr_pourover | 0.2024 |
| beanscene_ottawa | 0.2012 |
| thegrindreview | 0.1511 |
| liam_espresso | 0.1316 |

Betweenness centrality identifies customers who connect different parts of the network.

### 2.4 Customer Removal Test

The network was tested by removing the most important customer under each centrality measure.

- Removing `java_jules_ca`, the highest-betweenness customer, reduced the largest connected component to **74.14%** of the remaining network.
- Removing `beanscene_ottawa`, the highest-degree customer, left **98.80%** of the remaining network in its largest component.

This shows that a customer with many connections is not necessarily the most important person for connecting different groups. Betweenness centrality can reveal customers who act as bridges between communities.

### 2.5 Community Detection

The Louvain community detection method identified **6 communities**, with a modularity score of approximately **0.7458**.

The communities showed different engagement patterns:

1. **Ottawa community:** Mainly associated with local cafe events, pastries, menu updates, and pop-ups.
2. **Toronto community:** Focused on coffee pop-ups, latte art, and coffee crawls.
3. **Vancouver community:** Engaged with local coffee events and cafe-related content.
4. **Coffee education community:** Interested in coffee equipment, brewing techniques, and educational content.
5. **Product and giveaway community:** Engaged with giveaways, seasonal products, and coffee blend preferences.
6. **Small residual community:** Contained only a few customers.

The high modularity score suggests that the network has a clear community structure.

### 2.6 Network Recommendation

NorthStar Coffee should consider customers with high betweenness centrality as possible community ambassadors because they may connect different customer groups.

For example, `java_jules_ca` has the highest betweenness score. However, the account has only 17 comments, and its network position alone does not prove national influence. The company should validate audience reach, engagement, and customer consent before offering any ambassador partnership.

## 3. Mobile Application Analysis

### 3.1 Conversion Funnel

The app funnel was measured using these steps:

1. Viewed product
2. Added to cart
3. Began checkout
4. Purchased

The analysis compared app versions 4.9.2, 5.0.0, and 5.0.1.

| App version | Sessions | Views | Carts | Checkouts | Purchases | Crash rate |
|---|---:|---:|---:|---:|---:|---:|
| 4.9.2 | 29,385 | 21,293 | 5,914 | 3,861 | 3,188 | 0.93% |
| 5.0.0 | 6,639 | 4,753 | 1,308 | 893 | 464 | 5.59% |
| 5.0.1 | 7,041 | 5,124 | 1,360 | 914 | 729 | 0.95% |

Version 5.0.0 had a much higher crash rate than the other versions.

### 3.2 Purchase Conversion Comparison

The purchase-to-checkout conversion rates were:

| App version | Purchase-to-checkout rate |
|---|---:|
| 4.9.2 | 82.57% |
| 5.0.0 | 51.96% |
| 5.0.1 | 79.76% |

Version 5.0.0 had a significant decrease in purchase conversion.

The problem was especially noticeable on Android:

- Version 4.9.2 Android conversion: **83.47%**
- Version 5.0.0 Android conversion: **25.92%**
- Version 5.0.1 Android conversion: **78.63%**

The Android crash rate for version 5.0.0 was approximately **8.86%**, compared with approximately 1% for the other version and operating-system combinations.

This suggests that version 5.0.0 had a serious Android performance or checkout issue. Version 5.0.1 showed substantial improvement.

### 3.3 Estimated Lost Orders and Revenue

The Android conversion rate from version 4.9.2 was used as the baseline.

The baseline conversion rate was:

**1,803 purchases ÷ 2,160 checkouts = 83.47%**

Version 5.0.0 had 490 Android checkouts and 127 actual purchases.

Using the baseline conversion rate, approximately 409 purchases would have been expected. The estimated difference is approximately **282 lost orders**.

Using the average Android order value from version 4.9.2 of approximately $35.29, the estimated lost revenue is approximately **$9,952.10**.

This is an estimate, not proof that the app version caused every lost order. It assumes that the customer mix, average order value, and checkout conditions would have remained similar to the baseline period.

### 3.4 App Recommendation

NorthStar Coffee should:

- Test new app releases on Android and iOS before launch.
- Monitor crashes and checkout conversion separately by operating system.
- Investigate the Android checkout problems seen in version 5.0.0.
- Use automated testing and gradual releases to reduce the impact of future problems.

## 4. Geographic and Location Analysis

### 4.1 Provincial Activity

The analysis compared app sessions and purchases across Canadian provinces. Population was used to calculate activity per 100,000 residents.

The provinces with the highest raw session counts included:

| Province | Sessions |
|---|---:|
| Ontario | 16,811 |
| Quebec | 8,984 |
| British Columbia | 6,045 |
| Alberta | 5,416 |
| Nova Scotia | 2,095 |

Nova Scotia had approximately **192.20 sessions per 100,000 residents**, the highest rate among the provinces in the analysis.

This shows why population-normalized measures are useful: provinces with fewer total sessions may still have strong customer activity relative to their population.

### 4.2 Quebec Conversion Opportunity

Quebec had a view-to-cart conversion rate of approximately **15.47%**.

The rest of Canada had a view-to-cart conversion rate of approximately **30.71%**.

The difference is approximately **15.24 percentage points**.

This indicates that Quebec customers are viewing products but are less likely to add them to their carts compared with customers in the rest of Canada.

### 4.3 Search Volume

Search volume was also compared with provincial population.

In Quebec, searches per 100,000 residents included:

| Search term | Searches per 100,000 residents |
|---|---:|
| northstar coffee | 20.13 |
| café northstar | 46.60 |

The French search term had higher search activity than the English brand search term in Quebec.

This suggests that there is interest in the brand among French-speaking search users. However, the lower view-to-cart conversion rate suggests that the company may be losing potential customers during the product browsing and cart stage.

### 4.4 Estimated Additional Orders

The rest-of-Canada view-to-cart conversion rate was used as a possible target for Quebec.

If Quebec achieved the same view-to-cart rate while keeping its existing cart-to-checkout and checkout-to-purchase rates, the estimated opportunity would be approximately:

- **477 additional orders over four months**
- **119 additional orders per month**

This estimate assumes that Quebec's view-to-cart conversion improves to the rest-of-Canada rate and that later funnel conversion rates remain unchanged. It is an opportunity estimate, not a guaranteed result.

### 4.5 Geographic Recommendation

NorthStar Coffee should improve its Quebec customer experience by:

- Providing clear French-language product descriptions.
- Improving French-language product pages and shopping information.
- Reviewing the add-to-cart experience for French-speaking customers.
- Testing changes with Quebec customers and measuring conversion improvements.

The company should focus on improving conversion rather than assuming that Quebec lacks customer interest.

## 5. Business Recommendations

Based on the analysis, the following actions are recommended:

1. **Improve app reliability:** Investigate Android crashes and checkout problems, especially when releasing new app versions.
2. **Improve Quebec conversion:** Test French-language product pages and improve the product-to-cart experience.
3. **Build customer communities:** Identify customers who connect different groups and consider suitable ambassador partnerships after validating their reach and obtaining consent.
4. **Monitor performance:** Track app crashes, checkout conversion, and province-level performance regularly.
5. **Use population-adjusted data:** Compare provincial performance per 100,000 residents instead of relying only on raw totals.

## 6. Risk Register

The following table identifies the main risks associated with the analysis and proposed business actions.

| Risk | Probability (1–5) | Impact (1–5) | Score |
|---|---:|---:|---:|
| Customer privacy risk from using social media usernames and self-reported locations | 4 | 5 | 20 |
| Incorrectly attributing lost revenue to app version 5.0.0 without proving causation | 4 | 4 | 16 |
| Incomplete or inaccurate province and search-volume data leading to incorrect marketing decisions | 3 | 3 | 9 |

### Top Risk: Customer Privacy

Customer privacy is the highest risk because the analysis uses social media usernames, comments, and self-reported location information. If this information is not handled carefully, customers could be identified or their personal information could be exposed.

**Mitigation:**

- Remove or anonymize usernames when analysing the data.
- Use aggregated information instead of identifying individual customers.
- Restrict access to customer data to authorized team members.
- Obtain customer permission before contacting them for ambassador or marketing programs.
- Avoid publishing personal information or identifiable customer activity.

**How to Evaluate the Mitigation:**

- Check whether usernames and personal details have been removed from reports.
- Review who has access to the original dataset.
- Conduct regular privacy checks.
- Confirm that customer permission is obtained before using their information for promotional activities.

The probability and impact scores are analyst judgments based on the potential risks.

## 7. Conclusion

The analysis identified important customer communities, key network connectors, mobile app performance problems, and geographic sales opportunities for NorthStar Coffee.

The social network contained six communities with a strong community structure. Customers with high betweenness centrality may help connect different groups.

The app analysis showed that version 5.0.0 had a significant Android crash and checkout conversion problem. Version 5.0.1 showed improvement, but continued monitoring is important.

The geographic analysis identified Quebec as an important opportunity. Search activity exists, especially for the French-language search term, but the view-to-cart conversion rate is lower than in the rest of Canada.

Overall, NorthStar Coffee should prioritize app reliability, French-language shopping improvements, customer privacy, and regular monitoring of customer engagement and conversion performance.