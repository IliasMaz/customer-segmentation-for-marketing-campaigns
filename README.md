# 🛒 Customer Segmentation for Marketing Campaigns

A data-driven customer segmentation project using clustering techniques to identify distinct customer profiles and tailor marketing strategies for a retail/grocery business.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Features Engineering](#features-engineering)
- [Methodology](#methodology)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Key Insights](#key-insights)
- [Technologies](#technologies)

---

## 🎯 Overview

This project segments customers into meaningful groups based on purchasing behavior, demographics, and campaign response patterns. By applying unsupervised learning techniques (PCA + Agglomerative Clustering), we uncover four distinct customer clusters and provide actionable marketing recommendations for each.

---

## 📊 Dataset

**Source:** `MarketingCampaign.csv`

**Size:** 2,240 observations, 29 features

**Key Features:**

- **Demographics:** Year_Birth, Education, Marital_Status, Income
- **Products:** MntWines, MntFruits, MntMeatProducts, MntFishProducts, MntSweetProducts, MntGoldProds
- **Promotion:** AcceptedCmp1-5, Response, Complain
- **Place:** NumWebPurchases, NumCatalogPurchases, NumStorePurchases, NumWebVisitsMonth
- **Customer History:** Dt_Customer, Recency, NumDealsPurchases

---

## 🔧 Features Engineering

Created features to enhance segmentation:

| Feature        | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| `Customer_For` | Days since enrollment (calculated from enrollment date)      |
| `Age`          | Current age (2025 - Year_Birth)                              |
| `Spent`        | Total spending across all product categories                 |
| `Living_With`  | Living situation derived from marital status (Partner/Alone) |
| `Children`     | Total children in household (Kidhome + Teenhome)             |
| `Family_Size`  | Total household members (Living_With + Children)             |
| `Is_Parent`    | Binary flag indicating parenthood (1 if Children > 0)        |
| `Total_Promos` | Total accepted campaigns (sum of AcceptedCmp1-5)             |

**Education grouping:**

- Basic, 2n Cycle → Undergraduate
- Graduation → Graduate
- Master, PhD → Postgraduate

---

## 🔬 Methodology

### 1. Data Cleaning

- Dropped 24 rows with missing Income values (1.07% of data)
- Removed outliers: Age < 90, Income < 600,000

### 2. Preprocessing

- Label encoding for categorical variables (Education, Living_With)
- StandardScaler normalization

### 3. Dimensionality Reduction

- Applied **PCA** to reduce features to 3 principal components
- Preserved key variance while simplifying data structure

### 4. Clustering

- Used **Elbow Method** to determine optimal clusters (k=4)
- Applied **Agglomerative Clustering** on PCA-transformed data

### 5. Evaluation

- Visual analysis: 3D scatter plots, box plots, count plots
- Profile analysis: spending patterns, income, promotion acceptance, deal purchases

---

## 🎨 Results

### Cluster Profiles

#### **Cluster 0** – _Busy Family Shoppers_

- Parents (2–4 members, includes single parents)
- Most have teenagers
- Older demographic
- **Strategy:** Convenience + value packs. Multi-buy deals, meal kits, traditional + digital marketing.

#### **Cluster 1** – _Young Parents_

- Small families (≤3 members), one young child
- Younger demographic
- **Strategy:** Child-centric premium products. Organic baby items, social media campaigns, app coupons.

#### **Cluster 2** – _Affluent Couples/Singles_

- Not parents (≤2 members)
- Higher income, all ages
- **Strategy:** Premium/gourmet focus. Fine wines, imported goods, curated bundles, elegant newsletters.

#### **Cluster 3** – _Budget-Conscious Large Families_

- Parents (2–5 members), many with teens
- Older demographic, lower income
- **Strategy:** Maximize savings. Store brands, bulk sizes, loyalty rewards, weekly circulars.

---

## 💻 Installation

```bash
# Clone repository
git clone https://github.com/yourusername/customer-segmentation.git
cd customer-segmentation

# Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn yellowbrick
```

**Requirements:**

- Python 3.8+
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- yellowbrick

---

## 🚀 Usage

```bash
# Run the complete analysis
python customer_segmentation.py
```

**Expected outputs:**

- 3D cluster visualization
- Elbow method plot
- Cluster distribution plots
- Income vs. Spending scatter (colored by cluster)
- Promotion acceptance analysis
- Deal purchases by cluster

---

## 💡 Key Insights

📈 **Spending Patterns:**

- Cluster 3 (Affluent) has highest spending despite lower volume
- Cluster 1 (Young Parents) shows lowest spending but high engagement potential

🎁 **Promotion Sensitivity:**

- Cluster 3 accepts significantly more promotions
- Cluster 0 purchases the most deals (value-seeking behavior)

👨👩👧 **Family Dynamics:**

- 75% of customers are parents
- Teenager presence strongly correlates with bulk purchasing

💰 **Income Distribution:**

- Clear segmentation between premium (Cluster 2) and budget (Cluster 3) shoppers
- Income is a stronger predictor than age for purchasing behavior

---

## 🛠️ Technologies

- **Python** – Core programming language
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Visualization
- **Scikit-learn** – Machine learning (PCA, StandardScaler, AgglomerativeClustering)
- **Yellowbrick** – Elbow method visualization

---

## 📁 Project Structure

```
customer-segmentation/
│
├── MarketingCampaign.csv            # Raw dataset
├── customer_segmentation.ipynb        # Main analysis python notebook
├── README.md                        # Project documentation
├── Customer Clusters Profilling.docx # Final Insights & clusters Analysis
```

---

## 📧 Contact

**Ilias (Ηλίας)**
Mathematician | Data Scientist | Software Developer | Postgraduate

---

## 🙏 Acknowledgments

Dataset inspired by real-world retail marketing campaigns. Special thanks to the open-source data science community for tools and inspiration.
