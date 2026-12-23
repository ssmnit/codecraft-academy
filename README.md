# CodeCraft Academy | AI, ML, Python & Coding

Official hands-on Machine Learning & Coding repository for **CodeCraft Academy (`@learncodecraft`)**.

- **Live Website (Reels + ML Notes + Quiz):** [https://ssmnit.github.io/codecraft-academy/](https://ssmnit.github.io/codecraft-academy/)
- **Instagram Reels:** [@learncodecraft](https://www.instagram.com/learncodecraft)

---

## Repository Structure

```text
codecraft-academy/
├── index.html                          # Live GitHub Pages website (Reels, Notes, Quiz & Projects)
├── requirements.txt                    # Python dependencies for all projects
├── classification/                     # Complete Classification Mastery Track (8 End-to-End Projects)
│   ├── README.md                       # Master index + Algorithm Selection Cheat Sheet
│   ├── 01-logistic-regression-placement/
│   ├── 02-knn-delivery-tier/
│   ├── 03-naive-bayes-upi-spam/
│   ├── 04-decision-tree-finkart-loan/
│   ├── 05-svm-kernel-trick/
│   ├── 06-random-forest-churn/
│   ├── 07-boosting-credit-risk/
│   └── 08-metrics-imbalanced-mastery/
└── README.md
```

## How to Run Any Project

```bash
pip install -r requirements.txt
cd classification/04-decision-tree-finkart-loan
python train.py
```

Every project folder contains:
- `README.md` — Simple English explanation, rendered math equations, code walkthrough, visual plots, and Interview Q&As
- `notebook.ipynb` — Interactive Jupyter / Google Colab notebook
- `train.py` — Clean, commented Python implementation
- `data.csv` — Self-contained realistic dataset
- `plots/` — Generated high-resolution charts
