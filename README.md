<p align="center">
  <img src="docs/images/banner.png" alt="Nawah" width="420">
</p>

<h1 align="center">Nawah · نواة</h1>

<p align="center">
  <b>Screen startups in seconds, and know why.</b><br>
  An ML app that gives any startup a success score out of 100, shows the factors behind it, and flags the ones that need a human look.
</p>

<p align="center">
  <a href="https://nawah-screening.vercel.app"><b>Live app</b></a> ·
  <a href="https://nawah-api.onrender.com/docs">API docs</a>
</p>

---

## The problem

Investors get far more applications than they can read, and founders rarely find out why they were turned down. Both sides need the same thing: a quick, explainable first read on a startup.

## Two screens, one model

**For investors.** Upload a CSV of startups (or use the 2,559 preloaded Y Combinator companies). Nawah ranks them, sorts them into tiers (Strong signal, Needs review, Weak signal), and marks "wild cards": startups unusual enough that a model shouldn't decide alone.

**For founders.** Enter your startup and get a score out of 100, the factors that raised or lowered it, the group of similar companies you belong to, and practical advice.

## How it works

| Model | Question it answers |
|---|---|
| **Logistic Regression** (calibrated) | How likely is this startup to succeed? Score = probability × 100 |
| **K-Means** | What kind of startup is this, and which companies is it like? |
| **DBSCAN** | Is it unusual enough to need a human review? |

Trained on the [Complete Y Combinator Dataset 2005–2024](https://www.kaggle.com/datasets/supremesun/complete-ycombinator-dataset-from-2005-2024): about 5,000 companies, cleaned down to 2,559 with a known outcome.

## What we found

- **We removed the column that made the model look great.** With `team_size`, every model scored around 0.84 ROC-AUC. But `team_size` is the company's size *today*, so a dead startup always looks small. That leaks the answer. Without it, the honest score is **0.67 ROC-AUC**.
- **The limit is the data, not the model.** XGBoost reached the same level as Logistic Regression, so we kept Logistic Regression: same accuracy, and it can explain every score.
- **It still helps with screening.** The top 20% of startups by score succeeded **92%** of the time, the bottom 20% only **54%**.

## Stack

React + Vite on Vercel · FastAPI on Render · scikit-learn · Claude for the founder advice (written from the model's factors, with built-in rules as a fallback)

## Team

Final project of the Machine Learning course at Tuwaiq Academy.

| | Role |
|---|---|
| **Ahmed Alluqmani** · [@Ahmed-log11](https://github.com/Ahmed-log11) | Idea and product. Full app (frontend + backend), model integration and deployment, final model updates |
| **Jana Alzobidi** · [@JanaAlzobidi](https://github.com/JanaAlzobidi) | Data cleaning and EDA |
| **Abdulrhman Bagasher** · [@Abdulrhman3333](https://github.com/Abdulrhman3333) | Unsupervised models: K-Means and DBSCAN |
| **Leen** · [@Leen91DS](https://github.com/Leen91DS) | Supervised models: Logistic Regression, KNN, Random Forest |

## Run it yourself

```bash
# backend
cd app/backend
pip install -r requirements.txt
uvicorn main:app --reload        # API at localhost:8000/docs

# frontend (second terminal)
cd app/frontend
npm install
npm run dev                      # app at localhost:5173
```

The notebooks in [`notebooks/`](notebooks/) walk through cleaning, clustering and classification in order.
