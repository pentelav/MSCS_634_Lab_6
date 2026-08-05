# MSCS_634_Lab_6

### Purpose of Lab Work

The purpose of this lab was to apply association rule mining techniques to a retail market basket dataset to discover hidden purchasing patterns among customers. The Apriori and FP-Growth algorithms were used to identify frequent itemsets and generate association rules based on customer transactions. The analysis demonstrates how market basket analysis can support product recommendations, cross-selling strategies, inventory management, and customer purchasing behavior analysis.

### Dataset Analysis

The Market Basket Optimisation dataset contains 7,501 customer transactions with a maximum of 10 products per transaction. Each row represents a single customer purchase, while each column stores a purchased product. Since customers purchased different numbers of products, many cells contained missing values, which were removed during preprocessing. The transaction data was converted into a one-hot encoded format consisting of 120 unique products, making it suitable for association rule mining using the Apriori and FP-Growth algorithms.

### Association Rule Mining Approach

Customer transactions were converted into a binary transaction matrix using the TransactionEncoder. Frequent itemsets were generated using both the Apriori and FP-Growth algorithms with a minimum support threshold of 0.01. Association rules were then generated using a minimum confidence threshold of 0.30, and the strength of each rule was evaluated using support, confidence, and lift metrics.

### Key Insights from Analysis

Product frequency analysis showed that mineral water, eggs, spaghetti, french fries, chocolate, milk, green tea, ground beef, frozen vegetables, and pancakes were the most frequently purchased products. The co-occurrence heatmap indicated strong relationships among several frequently purchased products. Both the Apriori and FP-Growth algorithms generated 238 frequent itemsets using the selected support threshold, demonstrating consistent mining results across both algorithms.

### Association Rule Findings

The generated association rules revealed several meaningful product relationships. Strong associations were observed between products such as herb & pepper and ground beef, ground beef and spaghetti, and milk, frozen vegetables, and mineral water. Higher confidence values indicated reliable purchasing patterns, while lift values greater than one confirmed positive associations between products. These results can support recommendation systems, promotional campaigns, product bundling, and cross-selling strategies.

### Apriori and FP-Growth Comparison

Both the Apriori and FP-Growth algorithms produced the same 238 frequent itemsets when using the same support threshold. The execution time of both algorithms was very similar for this dataset. Although Apriori completed slightly faster during this execution, the difference was minimal. In general, FP-Growth is considered more efficient for larger datasets because it uses an FP-tree structure and avoids repeated candidate itemset generation and multiple database scans.

### Challenges and Solutions

The dataset contained missing values because customers purchased different numbers of products in each transaction. These missing entries were removed while creating transaction lists. The transactions were converted into a one-hot encoded format using TransactionEncoder, making the data compatible with both mining algorithms. Appropriate support and confidence thresholds were selected to generate meaningful frequent itemsets and association rules while minimizing insignificant patterns.

### Conclusion

The lab successfully implemented association rule mining using the Apriori and FP-Growth algorithms on the Market Basket Optimisation dataset. Both algorithms identified the same frequent itemsets and generated meaningful association rules that revealed customer purchasing behavior and product relationships. The discovered insights demonstrate the practical application of market basket analysis for product recommendations, inventory planning, marketing strategies, and business decision-making.
