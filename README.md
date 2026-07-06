# 📊 A/B Testing Analysis for Onboarding Flow Optimization

## Overview

This project presents a comprehensive statistical analysis of an A/B experiment designed to evaluate the effectiveness of a new onboarding flow for user signups. The objective was to determine whether the redesigned onboarding experience genuinely improved conversion rates or whether the observed uplift was influenced by differences in user composition across acquisition channels.

Rather than relying solely on topline metrics, the analysis follows a structured data science workflow involving exploratory data analysis, statistical hypothesis testing, segment-level evaluation, mix-adjusted effect estimation, and experiment validation.

---

## Problem Statement

A product growth team introduced a new onboarding flow and reported a higher overall conversion rate for the treatment group. Before recommending a full rollout, the goal was to verify whether:

- The improvement was statistically significant.
- The treatment benefited all user segments equally.
- The observed lift was affected by differences in user acquisition channels.
- The experiment appeared to be properly randomized.

---

## Dataset

The dataset contains **14,000 users**, with one record per user.

### Features

| Column | Description |
|---------|-------------|
| `user_id` | Unique user identifier |
| `segment` | User acquisition channel (Organic, Paid Search, Referral, Influencer, App Store) |
| `variant` | Experiment group (Control / Treatment) |
| `converted` | Signup outcome (1 = Converted, 0 = Dropped) |

---

## Analysis Workflow

The project follows an end-to-end experimental analysis pipeline:

- Data loading and validation
- Missing value and duplicate checks
- Overall conversion rate analysis
- Segment-wise conversion analysis
- Treatment lift calculation
- Statistical significance testing
- Mix-adjusted overall lift estimation
- Treatment assignment validation
- Business interpretation and recommendations

---

## Statistical Techniques Used

- Exploratory Data Analysis (EDA)
- Conversion Rate Analysis
- Percentage Point Lift Calculation
- Chi-Square Test of Independence
- Segment-wise Performance Analysis
- Weighted (Mix-Adjusted) Treatment Effect
- Treatment Assignment Validation

---

## Key Findings

### Overall Performance

- **Control Conversion Rate:** 19.82%
- **Treatment Conversion Rate:** 26.43%
- **Naive Lift:** **+6.61 percentage points**

Although the overall results initially suggested a strong improvement, further analysis revealed a different story.

---

### Segment-Level Insights

- **App Store** users experienced a significant improvement (+11.24 percentage points).
- **Referral** users showed a moderate positive lift that was not statistically significant.
- **Organic** and **Paid Search** users showed little to no improvement.
- **Influencer** results were considered unreliable due to the very small sample size.

---

### Mix-Adjusted Analysis

After accounting for differences in user acquisition mix:

- **Naive Lift:** 6.61 percentage points
- **Mix-Adjusted Lift:** **1.63 percentage points**

This demonstrates that much of the apparent improvement was driven by an imbalance in user composition rather than a universally better onboarding experience.

---

### Experiment Validation

A chi-square test revealed that treatment assignment was **not independent** of acquisition channel.

This indicates that certain user segments were disproportionately assigned to either the control or treatment group, introducing bias into the overall experiment results.

---

## Final Recommendation

Based on the analysis:

- ✅ Roll out the new onboarding flow for **App Store** users.
- ⚠️ Conduct additional experimentation for **Referral** users.
- ❌ Do not recommend a full rollout until the randomization imbalance is addressed.

---

## Project Structure

```text
.
├── assignment3.ipynb        # Complete analysis notebook
├── ANSWERS.md            # Detailed responses to assignment questions
├── answers.json          # Numeric outputs for automated evaluation
├── experiment_results.csv
└── README.md
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Jupyter Notebook
- Markdown

---

## Learning Outcomes

This project demonstrates practical skills in:

- A/B Testing
- Experimental Design
- Statistical Inference
- Hypothesis Testing
- Exploratory Data Analysis
- Business Analytics
- Data Interpretation
- Decision-Making with Data

---

## Author

**Bharti Verma**

Computer Engineering Undergraduate passionate about Data Science, Machine Learning, and building data-driven solutions.
