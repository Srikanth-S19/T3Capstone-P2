# Capstone Project: D2C Customer Churn Intelligence & Retention API

## Part 2 — RFM Segmentation & Retention Strategy

### Objective

The company wants to understand which customers should receive retention attention even before a machine-learning model is deployed. In this part, you must build RFM-based customer segments and recommend targeted retention actions.

### Tasks

1. Build RFM features using the order data:
   o    recency,
   o    frequency,
   o    monetary value.
2. Create at least five customer segments. You may use segment names such as:
   o    champions,
   o    loyal customers,
   o    at-risk customers,
   o    discount-sensitive customers,
   o    dormant customers,
   o    new customers,
   o    high-value but unhappy customers.
   You may define your own segment names, but the segmentation logic must be clearly explained.
3. Combine RFM with at least two additional non-RFM signals, such as:
   o    support complaints,
   o    return/refund rate,
   o    app/web activity,
   o    campaign engagement,
   o    category diversity,
   o    discount usage,
   o    membership tier.
4. Recommend a retention action for each segment.
5. Choose a limited campaign budget and explain which segment/customer group should be prioritized first.
6. Include a manual review section with at least 10 specific customer IDs where the retention decision is not obvious. For each such customer, explain what you would do and why.

### Execution Pre-Requisites :

1. Install Python along with Jupyter Notebook / VS Code or other software to read & execute ".ipynb" files, or use cloud-based programs such as Google Colab

2. Install additional python modules given in "requirements.txt"

3. Create sub-folder structure as below :
   
   ```
       ├───data
       └───images
   ```

4. Copy the files listed in "Input Data Files" section to "data" folder

### Input Data Files (Under "data" folder)

| File Name                   | Rows   | Description                                                                             |
| --------------------------- | ------ | --------------------------------------------------------------------------------------- |
| `customers.csv`             | 2,400  | Static customer profile and acquisition attributes                                      |
| `orders.csv`                | 10,009 | Full order-level transaction history (pre- and post-snapshot)                           |
| `support_tickets.csv`       | 1,921  | Customer-service interactions                                                           |
| `web_events_snapshot.csv`   | 2,400  | 30-day web/app activity as of snapshot date                                             |
| `churn_labels.csv`          | 2,400  | Target variable and train/val/test split assignment                                     |
| `rfm_modeling_snapshot.csv` | 2,400  | Pre-built, feature-engineered modeling table                                            |
| `intervention_history.csv`  | 2,400  | Most recent campaign/intervention per customer                                          |
| `clean_orders.csv`          | 8,128  | Orders file after removing duplicates and leakage entries (ordered after snapshot date) |

### Program Execution

```
Run Program "rfm_segmentation.ipynb"
```

### Output Data Files (Under "data" folder)

| File Name                     | Description                                                |
| ----------------------------- | ---------------------------------------------------------- |
| `engineered_rfm_features.csv` | Containing the new engineered features                     |
| `segments.csv`                | Containing the customers, along with the assigned segments |

### Output Images (Under "images" folder)

| File Name                                    | Description                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| `strategic_customer_segments_comparison.png` | Allocation / share of customers in each segment and churn rate for each segment |

### Documents

| File Name                  | Description                                                          |
| -------------------------- | -------------------------------------------------------------------- |
| `segmentation_strategy.md` | Segmentation Strategy                                                |
| `retention_strategy.md`    | Retention strategy for each segment                                  |
| `manual_review_cases.md`   | Review for 10 customer IDs where the decision is not straightforward |
