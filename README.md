# CDS3004 Data Mining Project
## E-Commerce Customer Segmentation via RFM & Unsupervised Learning

### 1. Project Overview & Key Results
This project applies RFM analysis and unsupervised learning to segment 5,000 e-commerce customers into four actionable personas. 
*   **Champions (23.0%)**: VIPs, recently active, high spend. (Protect)
*   **High-Value At-Risk (36.5%)**: Historically high spend, but inactive for ~156 days. (Urgent Recovery)
*   **Active Promising (14.5%)**: Recently active, moderate spend. (Develop)
*   **Hibernating (25.9%)**: Inactive, low spend. (Low-cost reactivation)

**Solutions:**
1.  **Differentiated Budget Allocation:** Allocated 60% of the marketing budget to the High-Value At-Risk group to maximize ROI.
2.  **Deployable CRM Metric (CVS):** Formulated a Customer Value Score: `CVS = 1.5(M) + 1.0(F) - 1.0(R)` to score any new customer in real-time.

### 2. Dataset
*   **Dataset:** `ecommerce_customer_behavior_dataset_v2.csv`
*   **Transaction Records:** 17049
*   **Unique Customers:** 5000
*   **Attributes:** 18
*   **Observation Period:** January 1, 2023 – March 25, 2024

### 3. Project Workflow
1. Data Loading and Cleaning
2. Exploratory Data Analysis (EDA)
3. RFM Feature Engineering
4. Log Transformation and Standardization
5. Optimal Cluster Number Selection
6. K-Means Clustering
7. PCA Visualization
8. Hierarchical Clustering and Model Evaluation
9. Customer Profiling
10. Targeted Marketing Strategies

### 4. Required Python Libraries
*   pandas
*   numpy
*   matplotlib
*   seaborn
*   scikit-learn
*   scipy

### 5. How to Run
1. Clone this repository or download the project files.
2. Install the required Python libraries (`pip install pandas numpy matplotlib seaborn scikit-learn scipy`).
3. Ensure the dataset (`ecommerce_customer_behavior_dataset_v2.csv`) is placed in the project directory.
4. Open the Jupyter Notebook (`.ipynb`).
5. Run all code cells in sequence to reproduce the analysis, model training, and plots.
