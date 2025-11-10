# is_it_worth_it
# 🎮 Is It Worth It?

**A Data-Science Exploration of Game Value**

“*Is It Worth It?*” is a predictive model designed to determine whether a video game is **worth playing** based on measurable production factors — such as **development time, publisher, platforms, and price** — without relying on popularity metrics like sales or critic scores.  

The goal: **build an honest, explainable system** that evaluates *worth* from a data-driven, player-centric perspective.

---

## 🧠 Project Overview

This project aims to:
- Collect and clean metadata from open game databases (e.g., IGDB or RAWG).
- Engineer transparent features that describe development scope, pricing, and release details.
- Train a binary classification model (`Worth It` / `Not Worth It`).
- Evaluate using **precision, recall, F1, and calibration** to reflect real-world decision trade-offs.
- Visualize and share findings through a clear, reproducible notebook workflow.

---

## 🧩 Why This Matters

Many recommendation models rely on *popularity bias* — they assume what sells or reviews well is “good.”  
This project flips that lens. By excluding sales and review data, it explores how **objective production metrics** relate to perceived value.

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| **Languages** | Python 3.11 |
| **Libraries** | pandas, scikit-learn, matplotlib, numpy, requests |
| **Data Sources** | RAWG / IGDB APIs, Steam data (optional) |
| **Environment** | Jupyter, .env for API keys |
| **Version Control** | Git + GitHub Actions (CI with pytest) |

---

## 🧪 Roadmap
- [x] Repository setup + structure  
- [ ] Data sourcing plan  
- [ ] Exploratory Data Analysis (EDA)  
- [ ] Feature engineering & selection  
- [ ] Baseline model (LogReg / RandomForest)  
- [ ] Model evaluation & calibration  
- [ ] Model card + documentation  
- [ ] Optional web demo  

---

## 📁 Repository Structure
