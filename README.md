# Project-5---TellCo-Analysis

# TellCo Telecom User Analytics --- Investment & Customer Satisfaction Analysis

## 1. Project Overview

This project performs an end-to-end **user analytics and customer
satisfaction analysis for TellCo**, a telecommunications company.

The business context is an investor considering the purchase of TellCo.
Before making an investment decision, the analysis is designed to
understand:

-   Customer behaviour
-   Network usage
-   Customer engagement
-   Customer experience
-   Customer satisfaction
-   Growth opportunities and operational risks

The notebook analyzes **one month of telecom xDR (experience Data
Record) data** and converts session-level network activity into
user-level engagement, experience, and satisfaction insights.

The analysis is organized into four major tasks:

1.  **Task 1 --- User Overview Analysis**
2.  **Task 2 --- User Engagement Analysis**
3.  **Task 3 --- Experience Analytics**
4.  **Task 4 --- Satisfaction Analysis**

The notebook also includes:

-   Exploratory Data Analysis (EDA)
-   PCA
-   K-Means clustering
-   Satisfaction scoring
-   Regression modeling
-   Model evaluation
-   MLflow/MLOps tracking
-   RMSE/loss convergence analysis
-   Actual vs. predicted visualization
-   CSV and SQLite export
-   Executive investment storytelling
-   Final visualization board

------------------------------------------------------------------------

## 2. Business Objective

The central business question is:

> **Should an investor consider TellCo an attractive telecom business
> based on customer usage, engagement, network experience, and
> satisfaction?**

The analysis does not attempt to produce a complete financial valuation
because the notebook does not contain revenue, churn, acquisition cost,
operating cost, or purchase-price information.

Instead, it provides an **operational and customer-analytics view** that
can support investment due diligence.

The final recommendation in the notebook is therefore a **conditional
BUY / proceed-to-diligence position**, rather than an unconditional
investment recommendation.

------------------------------------------------------------------------

## 3. Dataset

### Source file

The notebook loads:

``` text
telcom_data.csv
```

using:

``` python
df = pd.read_csv("telcom_data.csv")
```

The raw data contains telecom session/xDR information including:

-   User identifier (`MSISDN/Number`)
-   Bearer/session information
-   Session duration
-   Total download and upload traffic
-   Application-level traffic
-   TCP retransmission
-   RTT
-   Throughput
-   Handset manufacturer
-   Handset type

### Main application categories

The notebook creates total application traffic using Download + Upload
values for:

-   Social Media
-   Google
-   Email
-   YouTube
-   Netflix
-   Gaming
-   Other

### Network experience metrics

The analysis uses:

-   TCP retransmission
-   Average RTT
-   Average throughput
-   Handset type

------------------------------------------------------------------------

## 4. Tools & Technologies

### Programming

-   Python
-   Jupyter Notebook

### Data manipulation

-   Pandas
-   NumPy

### Visualization

-   Matplotlib
-   Seaborn

### Statistics

-   SciPy

### Machine Learning

-   Scikit-learn
-   StandardScaler
-   PCA
-   K-Means
-   Linear Regression
-   Ridge Regression
-   Random Forest Regression

### MLOps

-   MLflow
-   SQLite tracking backend

### Data storage/export

-   CSV
-   SQLite
-   Optional MySQL export

### Dashboard

The project can be extended with a Streamlit `app.py` dashboard using
the generated output files.

------------------------------------------------------------------------

# 5. Project Workflow

``` text
Raw Telecom xDR Data
        │
        ▼
Data Loading & Cleaning
        │
        ▼
Task 1 — User Overview
        │
        ├── Handset Analysis
        ├── User Aggregation
        ├── EDA
        ├── Correlation
        └── PCA
        │
        ▼
Task 2 — User Engagement
        │
        ├── Session Frequency
        ├── Session Duration
        ├── Total Traffic
        └── K-Means Clustering
        │
        ▼
Task 3 — Customer Experience
        │
        ├── TCP Retransmission
        ├── RTT
        ├── Throughput
        ├── Handset Experience
        └── Experience Clustering
        │
        ▼
Task 4 — Satisfaction
        │
        ├── Engagement Score
        ├── Experience Score
        ├── Satisfaction Score
        ├── Regression
        ├── Satisfaction Clustering
        └── Export / MLOps
        │
        ▼
Investment Storytelling & Recommendation
```

------------------------------------------------------------------------

# 6. Data Preparation & Cleaning

The notebook begins by loading the telecom dataset and inspecting:

-   Dataset shape
-   Data types
-   Descriptive statistics
-   Missing values
-   Missing-value percentages

### Missing-value treatment

For numeric columns, missing values are replaced with the **column
mean**.

For categorical columns, missing values are replaced with the **mode**.

This follows the cleaning rule implemented in the notebook.

### Column standardization

The notebook creates readable aliases for raw telecom column names, for
example:

  Raw field                       Analysis field
  ------------------------------- ------------------------
  `MSISDN/Number`                 `msisdn`
  `Handset Manufacturer`          `handset_manufacturer`
  `Handset Type`                  `handset_type`
  `Total DL (Bytes)`              `total_dl`
  `Total UL (Bytes)`              `total_ul`
  `Avg RTT DL (ms)`               `rtt_dl`
  `Avg RTT UL (ms)`               `rtt_ul`
  `Avg Bearer TP DL (kbps)`       `tp_dl`
  `Avg Bearer TP UL (kbps)`       `tp_ul`
  `TCP DL Retrans. Vol (Bytes)`   `tcp_dl`
  `TCP UL Retrans. Vol (Bytes)`   `tcp_ul`

### Application totals

For each application:

``` text
Application Total = Download Traffic + Upload Traffic
```

This is calculated for:

-   Social
-   Google
-   Email
-   YouTube
-   Netflix
-   Gaming
-   Other

The notebook also creates:

``` text
total_data = total_download + total_upload
```

------------------------------------------------------------------------

# 7. Task 1 --- User Overview Analysis

## 7.1 Top Handsets & Manufacturers

The notebook identifies the most common handset types and manufacturers.

The analysis highlights a strong concentration among major
manufacturers.

The notebook's business interpretation identifies:

-   Apple
-   Samsung
-   Huawei

as important manufacturers in the handset mix.

### Business recommendations

The notebook recommends:

1.  Partnering with leading manufacturers for co-branded device + data
    bundles.
2.  Targeting premium plans toward flagship-device users.
3.  Running device-swap campaigns for older or undefined devices where
    appropriate.

------------------------------------------------------------------------

## 7.2 User-Level Behaviour Aggregation

The session-level data is aggregated by `MSISDN`.

The user-level dataset captures:

-   Number of xDR sessions
-   Session duration
-   Total download traffic
-   Total upload traffic
-   Total traffic
-   Application-specific traffic

This converts raw session data into a customer-level view.

------------------------------------------------------------------------

## 7.3 Exploratory Data Analysis

The EDA covers:

### Variable descriptions

The notebook reviews variable types and their business meaning.

### Central tendency

The notebook calculates metrics such as:

-   Mean
-   Median
-   Other descriptive statistics

Large differences between mean and median are interpreted as potential
evidence of skewness and heavy-user behaviour.

### Dispersion

The analysis examines variation in numeric variables.

### Univariate visualization

Distribution plots are used to understand the shape and spread of
important variables.

### Bivariate analysis

Application traffic is compared with total download + upload traffic.

The notebook specifically highlights Gaming and, in some analyses, Other
as strong contributors to overall data volume.

Streaming applications such as Netflix and YouTube are identified as
potential growth/upsell areas.

------------------------------------------------------------------------

## 7.4 Duration Segmentation

Users are segmented using the top five duration deciles.

This transformation helps identify users with relatively high session
duration and supports behavioural segmentation.

------------------------------------------------------------------------

## 7.5 Correlation Analysis

An application-level correlation matrix is generated.

The notebook interprets weak correlations between several applications
as evidence that different users may specialize in different usage
patterns.

For example:

-   Gaming-heavy users may differ from social-heavy users.
-   Stronger YouTube--Netflix relationships can indicate a
    streaming-oriented usage persona.

------------------------------------------------------------------------

## 7.6 PCA --- Principal Component Analysis

PCA is applied to reduce the dimensionality of application-usage
features.

The notebook's conclusions are:

-   A few principal components capture a substantial amount of
    application-usage variation.
-   PC1 generally represents overall usage heaviness, with high-volume
    applications such as Gaming/Other contributing strongly.
-   PC2 can help separate streaming behaviour from social/email
    behaviour.
-   Raw application features or a small number of principal components
    can be used for downstream analysis depending on the modeling
    objective.

### Business value

PCA helps simplify a high-dimensional application-usage dataset and can
support segmentation and modeling without retaining every correlated
feature.

------------------------------------------------------------------------

# 8. Task 2 --- User Engagement Analysis

## 8.1 Engagement Definition

Customer engagement is measured using three main metrics:

1.  **Session frequency**
2.  **Session duration**
3.  **Session total traffic (Download + Upload)**

These metrics represent how often, how long, and how heavily a customer
uses the network.

------------------------------------------------------------------------

## 8.2 K-Means Engagement Clustering

The notebook standardizes the engagement metrics and applies:

``` python
KMeans(n_clusters=3, random_state=42, n_init=10)
```

Three engagement groups are identified.

### Cluster 0 --- Highly Engaged Users

The notebook identifies Cluster 0 as the most engaged group because it
has:

-   The highest session frequency
-   Relatively high session traffic

The notebook reports approximately:

-   Session frequency: 2.17
-   Session traffic: approximately 1.00 GB

### Cluster 1 --- Moderate Engagement Users

Cluster 1 represents mainstream/moderate engagement.

The notebook reports:

-   Session frequency around 1.03
-   Shorter average session duration
-   Average session traffic around 504 MB

### Cluster 2 --- Less Engaged Users

Cluster 2 is identified as the less-engaged group based particularly on
lower session traffic.

The notebook reports:

-   Session frequency around 1.03
-   Average session traffic around 491 MB
-   Relatively long sessions but lower overall traffic

------------------------------------------------------------------------

## 8.3 Engagement Business Strategy

### Highly engaged customers

Prioritize:

-   Retention programs
-   Loyalty benefits
-   Personalized offers
-   High-quality network experience

### Moderate users

Use:

-   Targeted offers
-   Usage incentives
-   Personalized plans

to increase frequency and overall consumption.

### Less engaged users

Use:

-   Data-plan campaigns
-   Application-specific offers
-   Personalized promotions

to increase network usage.

------------------------------------------------------------------------

## 8.4 Application Engagement

The notebook identifies the top users and top applications by traffic.

The final storytelling emphasizes the dominance of **Gaming** in
application traffic, with Netflix and YouTube contributing comparatively
less.

------------------------------------------------------------------------

## 8.5 Elbow Method

The notebook also uses the Elbow method to examine alternative values of
K.

This provides an additional operational segmentation perspective while
retaining the mandated k=3 engagement clustering for the engagement
score calculation.

------------------------------------------------------------------------

# 9. Task 3 --- Experience Analytics

## 9.1 Experience Metrics

Customer experience is modeled using network-quality indicators:

-   TCP retransmission
-   RTT
-   Throughput
-   Handset type

### Per-session calculations

The notebook calculates:

``` text
TCP retransmission
    = TCP DL retransmission + TCP UL retransmission
```

``` text
Average RTT
    = (RTT DL + RTT UL) / 2
```

``` text
Average throughput
    = (Throughput DL + Throughput UL) / 2
```

These metrics are then aggregated at user level.

------------------------------------------------------------------------

## 9.2 Experience Data Cleaning

Numeric experience variables are treated for missing values and outliers
using the notebook's mean-based cleaning approach.

Handset type is filled using the mode.

Undefined/invalid handset-type values are also handled using the
available mode where applicable.

------------------------------------------------------------------------

## 9.3 Experience Distribution

The notebook visualizes:

-   TCP retransmission distribution
-   RTT distribution
-   Throughput distribution

These distributions help identify unusual network behaviour and
variation across customers.

------------------------------------------------------------------------

## 9.4 Top / Bottom / Frequent Values

For each experience metric, the notebook reports:

-   Top 10 values
-   Bottom 10 values
-   10 most frequent values

This provides both statistical and operational visibility into network
quality.

------------------------------------------------------------------------

## 9.5 Handset-Level Experience

The notebook compares handset types using:

### Average throughput

Higher throughput indicates better perceived network speed.

### Average TCP retransmission

Higher retransmission can indicate potential network/radio issues or
device-related limitations.

The notebook suggests that high-retransmission handset types can be
candidates for:

-   Network troubleshooting
-   Device-upgrade campaigns
-   Experience improvement initiatives

------------------------------------------------------------------------

## 9.6 Experience Clustering

Experience metrics are standardized and segmented using:

``` python
KMeans(n_clusters=3, random_state=42, n_init=10)
```

The notebook defines the worst experience cluster using a combined
ranking based on:

-   High TCP retransmission
-   High RTT
-   Low throughput

The best experience cluster is identified using the opposite pattern.

This cluster becomes important later when calculating the experience
component of satisfaction.

------------------------------------------------------------------------

# 10. Task 4 --- Satisfaction Analysis

## 10.1 Engagement & Experience Scores

The engagement and experience datasets are merged by user ID.

### Engagement score

The notebook calculates the Euclidean distance from the **less-engaged
cluster center**.

``` text
Engagement Score
= distance from less-engaged cluster center
```

### Experience score

The notebook calculates the Euclidean distance from the
**worst-experience cluster center**.

``` text
Experience Score
= distance from worst-experience cluster center
```

Both are calculated using standardized feature spaces.

------------------------------------------------------------------------

# 11. Satisfaction Score

The notebook defines:

``` text
Satisfaction Score
= (Engagement Score + Experience Score) / 2
```

This produces a single user-level satisfaction measure combining
engagement and network experience.

The notebook then identifies the top 10 customers by satisfaction score.

Output:

``` text
task4_top10_satisfied.csv
```

------------------------------------------------------------------------

# 12. Task 4.3 --- Satisfaction Regression

The notebook compares three regression models:

1.  Linear Regression
2.  Ridge Regression
3.  Random Forest Regression

### Features

The regression model uses:

-   Engagement metrics
-   TCP retransmission
-   RTT
-   Throughput

The data is split into:

``` text
80% Training
20% Testing
```

with:

``` python
random_state=42
```

### Evaluation metrics

The models are evaluated using:

-   R²
-   RMSE
-   MAE

The model with the highest R² is selected as the best model.

The comparison is saved as:

``` text
outputs/task4_model_comparison.csv
```

------------------------------------------------------------------------

# 13. Satisfaction Clustering

A separate K-Means model with:

``` python
KMeans(n_clusters=2, random_state=42, n_init=10)
```

is applied to:

-   Engagement score
-   Experience score

This creates two satisfaction-oriented customer groups.

The notebook then calculates, for each cluster:

-   Number of users
-   Average satisfaction
-   Average experience
-   Average engagement

Output:

``` text
task4_cluster_agg.csv
```

------------------------------------------------------------------------

# 14. Task 4.6 --- Data Export

The final user-level satisfaction table contains:

-   User ID
-   Engagement score
-   Experience score
-   Satisfaction score

It is exported to:

``` text
user_satisfaction_scores.csv
```

The notebook also creates a local SQLite database:

``` text
tellco_satisfaction.db
```

with table:

``` text
user_satisfaction
```

A sample SQL query is demonstrated:

``` sql
SELECT * FROM user_satisfaction LIMIT 10;
```

### MySQL

The notebook includes an optional MySQL export path.

If local MySQL is configured, the same table can be written to MySQL.

If MySQL is unavailable, the project retains CSV and SQLite outputs as
fallbacks.

------------------------------------------------------------------------

# 15. Task 4.7 --- MLOps / MLflow Tracking

The notebook installs and uses MLflow for experiment tracking.

The MLflow experiment is:

``` text
tellco_satisfaction
```

The tracking database is:

``` text
mlflow.db
```

The run records:

-   Code version
-   Start time
-   End time
-   Source/data path
-   Model type
-   Features
-   Test size
-   Random state
-   R²
-   RMSE
-   MAE
-   RMSE convergence stages
-   Model artifact
-   Output artifacts

This improves experiment reproducibility and provides an auditable
record of the modeling run.

------------------------------------------------------------------------

# 16. RMSE / Loss Convergence

For Random Forest, the notebook evaluates increasing numbers of
estimators:

``` text
10
25
50
75
100
```

The RMSE decreases from approximately:

``` text
0.0549 at 10 trees
```

to:

``` text
0.0498 at 100 trees
```

The largest improvement occurs early, especially between 10 and 25
trees, after which the improvement becomes smaller.

### Interpretation

The convergence behaviour indicates increasing model stability as the
number of trees increases.

The notebook therefore supports the use of **100 trees** for the final
Random Forest configuration.

Output:

``` text
mlflow_rmse_convergence.png
```

------------------------------------------------------------------------

# 17. Actual vs Predicted Satisfaction

The notebook compares:

-   Actual satisfaction score
-   Predicted satisfaction score

using the Random Forest model.

A diagonal reference line represents perfect prediction.

The notebook's storytelling states that the observations closely follow
the diagonal, indicating strong alignment between actual and predicted
satisfaction.

The notebook reports:

``` text
R² = 0.9964
MAE = 0.0243
```

for the visualization/model result documented in the notebook.

Output:

``` text
task4_actual_vs_predicted.png
```

------------------------------------------------------------------------

# 18. Final Investment Storytelling

The notebook combines findings from all four tasks into an
investment-oriented view.

## Customer / handset finding

Apple leads the handset market, followed by Samsung and Huawei,
indicating concentration among the top manufacturers.

## Application usage finding

Gaming dominates application traffic by a very large margin.

Netflix and YouTube contribute comparatively less traffic but represent
potential streaming-oriented growth opportunities.

## Engagement finding

The K-Means analysis identifies distinct customer engagement tiers.

These tiers can support differentiated:

-   Retention
-   Pricing
-   Marketing
-   Resource allocation

strategies.

## Experience finding

Experience clusters expose differences in:

-   TCP retransmission
-   RTT
-   Throughput

The worst-experience segment provides a specific target for
network-quality improvement.

## Satisfaction finding

The satisfaction framework combines engagement and experience into a
single user-level score.

The regression analysis indicates that satisfaction can be modeled from
engagement and network-experience features.

------------------------------------------------------------------------

# 19. Growth Potential Recommendation

The notebook presents the following data-driven growth opportunities.

### 1. Gaming / streaming monetization

High concentration of traffic in applications such as Gaming and
Streaming can support:

-   Application-specific bundles
-   Premium data plans
-   Heavy-user packages

### 2. Engagement-based plans

Customer engagement tiers can be used to create differentiated offers.

### 3. Network-quality improvement

The worst experience cluster provides a clear operational target for:

-   QoS improvement
-   Network troubleshooting
-   Device-upgrade programs

### 4. Retention programs

High-value/high-engagement users should be prioritized for loyalty and
retention initiatives.

------------------------------------------------------------------------

# 20. Final Buy Recommendation

The notebook recommends a:

## Conditional BUY / Proceed to Diligence

The recommendation depends on three conditions:

1.  TellCo can monetize gaming/streaming-heavy users through premium or
    targeted plans.
2.  The company has the ability and budget to improve the
    worst-experience segment.
3.  Retention programs can protect and expand the less-engaged and
    high-value customer segments.

However, the notebook explicitly notes that the available data does
**not** include:

-   Revenue
-   Churn
-   Operating costs
-   Capex
-   Customer acquisition costs
-   Purchase/asking price

Therefore, the analysis should not be interpreted as a fully priced
investment valuation.

The appropriate conclusion is an **operational green light and
recommendation to proceed with further financial and commercial due
diligence**.

------------------------------------------------------------------------

# 21. Key Limitations

The notebook identifies several limitations.

### 1. Mean imputation

Missing values and outliers are handled using mean-based treatment for
numeric fields.

This can reduce variance and potentially bias extreme observations.

### 2. No financial information

Revenue, churn, cost, and purchase-price data are not included.

Therefore, financial return and valuation cannot be fully assessed.

### 3. Handset data quality

Undefined handset values and possible MSISDN data-quality issues can
affect handset-level analysis.

### 4. Cross-sectional data

The dataset represents a one-month xDR snapshot.

It does not provide long-term customer cohort behaviour or retention
history.

### 5. Database dependency

MySQL export depends on local MySQL availability and configuration.

CSV and SQLite are provided as fallback outputs.

### 6. Unsupervised clustering

PCA and K-Means are unsupervised techniques.

Cluster labels such as "highly engaged", "less engaged", "best
experience", and "worst experience" are analytical interpretations
rather than ground-truth labels.

------------------------------------------------------------------------

# 22. Main Output Files

The project generates or uses the following important outputs.

  File                              Purpose
  --------------------------------- -------------------------------------
  `task1_top_handsets.png`          Top handset visualization
  `task1_pca.png`                   PCA visualization
  `task2_clusters_k3.png`           Engagement clusters
  `task2_elbow.png`                 Engagement K selection
  `task2_top3_apps.png`             Top application usage
  `task3_experience_clusters.png`   Experience clusters
  `task3_handset_experience.png`    Handset experience comparison
  `task4_cluster_agg.csv`           Satisfaction cluster summary
  `task4_model_comparison.csv`      Regression model comparison
  `task4_regression.png`            Regression visualization
  `task4_sat_clusters.png`          Satisfaction clusters
  `task4_top10_satisfied.csv`       Top 10 satisfaction users
  `task4_actual_vs_predicted.png`   Actual vs predicted satisfaction
  `mlflow_loss_convergence.csv`     RMSE convergence data
  `mlflow_rmse_convergence.png`     RMSE convergence chart
  `mlops_tracking_report.json`      MLOps tracking report
  `mlops_tracking_report.csv`       MLOps tracking summary
  `user_satisfaction_scores.csv`    Final user-level satisfaction table
  `tellco_satisfaction.db`          SQLite database
  `final_executive_summary.csv`     Executive summary
  `final_insight_board.png`         Final dashboard/insight board
  `mlflow.db`                       MLflow tracking database

------------------------------------------------------------------------

# 23. Notebook Structure

The main notebook follows this structure:

``` text
1. Load & Clean the Data

Task 1 — User Overview Analysis
    1.0 Top Handsets & Manufacturers
    1.1 User Behaviour Overview
    1.2 Exploratory Data Analysis
        - Variable descriptions
        - Basic metrics
        - Dispersion
        - Univariate analysis
        - Bivariate analysis
        - Duration segmentation
        - Correlation analysis
        - PCA

Task 2 — User Engagement Analysis
    2.1 Aggregate metrics & top customers
    K-Means clustering
    Application engagement
    Elbow method

Task 3 — Experience Analytics
    3.1 Aggregate & clean experience metrics
    3.2 Top / bottom / frequent values
    3.3 Throughput & TCP by handset
    3.4 Experience clustering

Task 4 — Satisfaction Analysis
    4.1 Engagement & Experience scores
    4.2 Satisfaction score & top 10 customers
    4.3 Regression model
    4.4 Satisfaction clustering
    4.5 Cluster-level satisfaction
    4.6 Data export
    4.7 MLOps / MLflow tracking

    RMSE / Loss Convergence
    Actual vs Predicted Satisfaction

Final Submission
    Investment Storytelling Summary
    Final Insight Board
    Growth Potential Recommendation
    Final Buy Recommendation
```

------------------------------------------------------------------------

# 24. How to Run the Project

## Step 1 --- Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn mlflow sqlalchemy pymysql streamlit
```

Alternatively, install packages from the notebook cells where required.

## Step 2 --- Place the dataset

Keep:

``` text
telcom_data.csv
```

in the project directory accessible by the notebook.

## Step 3 --- Open the notebook

Open:

``` text
project5.ipynb
```

or the final storytelling notebook.

## Step 4 --- Run cells sequentially

Run the notebook from top to bottom because later tasks depend on
objects generated earlier, including:

-   `df`
-   `user_clean`
-   `engagement`
-   `experience`
-   `sat`
-   `X_train`
-   `X_test`
-   `best_model`

## Step 5 --- Review generated outputs

Most project artifacts are saved in the project's output directory.

------------------------------------------------------------------------

# 25. Optional Streamlit Dashboard

A Streamlit dashboard can be created using the generated CSV, PNG, and
MLflow outputs.

Recommended project structure:

``` text
Project 5/
│
├── project5.ipynb
├── app.py
├── telcom_data.csv
├── mlflow.db
│
├── outputs/
│   ├── user_satisfaction_scores.csv
│   ├── task4_model_comparison.csv
│   ├── mlops_tracking_report.json
│   ├── final_insight_board.png
│   └── ...
│
└── README.md
```

Run the dashboard from the project directory:

``` bash
streamlit run app.py
```

The dashboard can present:

-   Total users
-   Average engagement
-   Average experience
-   Average satisfaction
-   Satisfaction distribution
-   Engagement vs experience
-   Model performance
-   Final insight board

------------------------------------------------------------------------

# 26. Reproducibility

The notebook uses fixed random states for key machine-learning
operations, including:

``` python
random_state=42
```

This is used in:

-   Train/test split
-   K-Means clustering
-   Random Forest regression

The use of MLflow additionally provides experiment tracking for the
final satisfaction regression run.

------------------------------------------------------------------------

# 27. Executive Takeaway

The analysis suggests that TellCo has an identifiable and potentially
monetizable customer usage structure.

The strongest opportunities are:

-   Monetizing heavy Gaming/Streaming usage
-   Segmenting customers by engagement
-   Improving the worst network-experience segment
-   Protecting high-value engaged users through retention programs
-   Using customer and network KPIs to operationalize satisfaction
    improvement

At the same time, the absence of financial and churn information means
the investment decision requires additional diligence.

### Final position

> **Conditional BUY / Proceed to Diligence**`        

The data supports an attractive operational opportunity, but a final
investment decision should be made only after validating valuation,
revenue, churn, cost, and network-investment assumptions.

------------------------------------------------------------------------

## Author / Project

**Project:** TellCo Telecom User Analytics\
**Focus:** Customer Behaviour, Engagement, Experience & Satisfaction\
**Methodology:** EDA + PCA + K-Means + Regression + MLOps\
**Primary Deliverable:** Investment-oriented analytical storytelling
