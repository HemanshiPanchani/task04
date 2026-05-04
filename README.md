# 📊 Data Storytelling & Statistical Validation

> **End-to-End Business Intelligence Project** — EDA → Insights → Hypothesis Testing → Presentation

---

## 🎯 Project Objective

Analyze customer transaction data to identify the root cause of an 18% Q3 retention drop, validate findings with statistical tests, and deliver a boardroom-ready presentation with actionable recommendations.

---

## 📁 Repository Structure

```
📁 data-storytelling-project/
├── 📁 data/
│   └── dataset_description.md        # Dataset schema & source info
├── 📁 notebooks/
│   ├── part1_eda.ipynb               # Exploratory Data Analysis
│   ├── part2_visualization.ipynb     # Charts & Trends
│   ├── part3_insights.ipynb          # Deep Dive Insights
│   └── part4_hypothesis_testing.py   # Statistical Testing ← THIS FILE
├── 📁 presentation/
│   └── DataStorytelling_Presentation.pptx  ← FINAL DECK
├── 📁 hypothesis_summary/
│   └── hypothesis_testing_summary.txt      ← RESULTS SUMMARY
└── README.md
```

---

## 🔍 Key Findings

| Finding | Detail |
|---|---|
| **Retention Drop** | Customer retention fell from 84% (Q1) to 66% (Q3) — an 18-point decline |
| **Root Cause** | Checkout abandonment (not pricing) — particularly on mobile devices |
| **Device Gap** | Desktop CVR: 42% vs Mobile CVR: 28% — a 14-point gap |
| **Revenue Peak** | Revenue peaked in June (₹575K) and fell 22% by September |

---

## 🧪 Hypothesis Testing

**Hypothesis:** The new website layout led to a statistically significant increase in conversion rate.

| Parameter | Value |
|---|---|
| **Test** | Chi-Squared + Z-test for proportions |
| **H₀** | CVR_A = CVR_B (no effect) |
| **H₁** | CVR_B > CVR_A (new layout improves CVR) |
| **α** | 0.05 |
| **P-Value** | 0.0409 |
| **Decision** | ✅ REJECT H₀ |
| **CVR Lift** | +3.4% (95% CI: −0.4% to +7.2%) |

**Business Conclusion:** The new layout produced a statistically significant improvement. At 50,000 monthly users, this represents ~1,700 additional conversions/month.

---

## 📣 Recommendations (Call to Action)

1. **Deploy New Layout** — Roll out to 100% of users immediately
2. **Mobile UX Redesign** — Reduce checkout steps from 5 → 3, add guest checkout
3. **Q4 Re-Engagement Campaign** — Target churned Q3 users with personalized outreach

---

## 🛠️ How to Run

```bash
# Install dependencies
pip install scipy numpy pandas

# Run hypothesis test
python notebooks/part4_hypothesis_testing.py
```

---

## 🎬 LinkedIn Presentation

📺 [Watch the 7-minute stakeholder walkthrough here](#) ← Add your video link

---

## 📌 Tools & Technologies

`Python` · `SciPy` · `NumPy` · `PowerPoint (pptxgenjs)` · `Chi-Squared Test` · `Z-Test`

---

*Project completed as part of the Data Analytics Capstone — Data Storytelling & Statistical Validation module.*
