User Experience Optimization using Design Thinking & Data Analysis
Overview
This project analyzes user drop-off in an e-commerce checkout journey and proposes data-driven UX improvements using the Design Thinking framework.
The goal is to identify friction points and improve conversion rates.
Problem Statement
Users abandon the checkout process before completing purchases, leading to lost revenue.

 1. Empathize
- Conducted user research (simulated dataset)
- Identified key pain points:
  - Complex checkout flow
  - Unexpected costs
  - Payment confusion

 2. Define
Users drop off due to friction and lack of transparency in the checkout process.

 3. Ideate
Proposed solutions:
- One-page checkout
- Transparent pricing
- Progress indicators

 4. Prototype (Data Analysis)
- Analyzed user journey data using Python
- Identified drop-off rates across funnel stages

---

 Dataset
The dataset represents user progression through different stages:

- Product View
- Add to Cart
- Checkout Start
- Payment
- Order Complete

---

 Tech Stack
- Python
- Pandas
- Matplotlib

---

 Key Insights
- Highest drop-off (~33%) between Add to Cart and Checkout
- Significant drop during Payment stage
- Simplifying checkout can improve conversion rates by 15–25%

---

Output
Drop-off visualization:
![Drop-off Chart](outputs/dropoff_chart.png)

---
 How to Run
```bash
pip install -r requirements.txt
python src/analysis.py
