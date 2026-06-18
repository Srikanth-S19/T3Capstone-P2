To optimize retention marketing and protect core revenue streams, we have engineered **seven mutually exclusive customer segments**. These segments are built using a hierarchical rule-based system that combines transactional metrics (RFM), customer support friction, and web/app behavioral engagement from `rfm_modeling_snapshot.csv` and `intervention_history.csv`.

---

### Segment Summary Performance Table

The complete user-level segment assignment list has been exported `customer_segments_assignments.csv`. The operational characteristics of each segment are detailed below:

| Segment Name                | Customer Count | Share of Base (%) | Avg Recency (Days) | Avg 180d Orders | Avg 180d Spend (Rs) | Observed Churn Rate (%) | Churn Risk Tier  |
| --------------------------- | -------------- | ----------------- | ------------------ | --------------- | ------------------- | ----------------------- | ---------------- |
| **Core Champions**          | 201            | $8.38\%$          | $20.14$            | $3.70$          | $2,694.39$          | **$8.46\%$**            | Elite/Secure     |
| **Active Casuals**          | 616            | $25.67\%$         | $20.60$            | $1.37$          | $997.23$            | **$18.18\%$**           | Low Risk         |
| **Frustrated Escalators**   | 202            | $8.42\%$          | $34.40$            | $2.44$          | $1,786.94$          | **$30.69\%$**           | Operational Risk |
| **Loyal at Risk**           | 158            | $6.58\%$          | $81.39$            | $3.37$          | $2,481.58$          | **$29.11\%$**           | Medium Risk      |
| **High-Intent Abandoners**  | 96             | $4.00\%$          | $105.33$           | $1.28$          | $1,034.41$          | **$47.92\%$**           | Critical Windows |
| **Completely Detached**     | 556            | $23.17\%$         | $178.26$           | $0.94$          | $708.70$            | **$74.64\%$**           | Severe Slipped   |
| **Dormant One-Time Buyers** | 571            | $23.79\%$         | $111.96$           | $1.00$          | $751.62$            | **$75.13\%$**           | Severe Slipped   |

### In-Depth Segmentation Logic and Strategy

<img src="file:///C:/Users/homeadm/AppData/Roaming/marktext/images/2026-06-18-13-52-09-image.png" title="" alt="" width="660">

#### 1. Frustrated Escalators (Operational Crisis Segment)

* **Segmentation Logic:** Isolated first in our classification system. Includes any customer with $\ge 2$ support tickets filed in the past 90 days OR whose average support case resolution time exceeded $30$ hours.
* **Strategic Value:** This segment accounts for **$8.42\%$** of our base. These are valuable customers (averaging $1,786.94$ in spending) who are actively pulling away due to customer service friction. Their churn rate stands at an elevated **$30.69\%$**. They should be routed directly to VIP support teams for resolution rather than standard marketing campaigns.

#### 2. Core Champions (The Financial Engine)

* **Segmentation Logic:** Customers with $\ge 3$ orders over the past 180 days AND an active purchase record within the last 45 days.
* **Strategic Value:** Representing **$8.38\%$** of the customer base, this segment generates the highest financial return, with an average spending of **$\$2,694.39$**. They are highly secure, exhibiting an incredibly low churn rate of **$8.46\%$**. Retention strategies should focus on appreciation, exclusive product access, and loyalty perks rather than aggressive discounting.

#### 3. Active Casuals (Growing Mid-Tier)

* **Segmentation Logic:** Low-to-mid frequency buyers (1 or 2 historical orders) who have remained active within the last 45 days.
* **Strategic Value:** This is our largest active user group, accounting for **$25.67\%$** of the customer base. They remain healthy with an $18.18\%$ churn rate. Marketing efforts should focus on cross-selling and product discovery to turn these single-item buyers into high-frequency brand advocates.

#### 4. Loyal at Risk (Slipping High-Value Accounts)

* **Segmentation Logic:** High-frequency repeat buyers ($\ge 3$ orders) who have crossed into a prolonged period of transactional inactivity ($> 45$ days since last purchase).
* **Strategic Value:** This is a small but highly critical segment (**$6.58\%$** share). They are historically high spenders (averaging $Rs 2,481.58$), but their churn rate has increased to **$29.11\%$**. They require urgent re-engagement campaigns, such as direct outreach or personalized incentives, to prevent permanent churn.

#### 5. High-Intent Abandoners (Digital Active, Transactional Idle)

* **Segmentation Logic:** Customers who have not completed a purchase in over 45 days, but have registered $\ge 2$ cart abandonment events on the app/web platform within the last 30 days.
* **Strategic Value:** Making up **$4.00\%$** of the base, these users have a moderate churn rate of **$47.92\%$**. Although they haven't completed a transaction recently, their shopping behavior shows clear interest. They are prime targets for automated, low-cost cart recovery triggers or personalized checkout incentives.

#### 6. Dormant One-Time Buyers (The Conversion Failure Leak)

* **Segmentation Logic:** Customers who made exactly 1 order historically and have been inactive for over 45 days.
* **Strategic Value:** This segment represents a massive profit leak, accounting for **$23.79\%$** of all customer profiles. They have crossed a critical retention threshold, exhibiting an alarming **$75.13\%$ churn rate**. This indicates a failure to properly onboard customers after their initial purchase, highlighting the need for immediate post-purchase engagement workflows.

#### 7. Completely Detached (Severe Drop-Off)

* **Segmentation Logic:** Customers with low total orders (0-2) who have crossed into long-term transactional inactivity ($> 45$ days) and show low digital engagement (fewer than 2 cart abandonments).
* **Strategic Value:** Representing **$23.17\%$** of the base, this group exhibits a high **$74.64\%$ churn rate** and an average recency gap of **$178.26$ days**. Winning back these accounts is highly capital-intensive and has a low success rate, meaning they should receive lower priority compared to high-value, slipping segments like the *Loyal at Risk*.
