# Dataset: Breast Cancer Wisconsin (Diagnostic) (Task A1)

- **Source**: UCI Machine Learning Repository (ID: 17) / `sklearn.datasets.load_breast_cancer`
- **URL**: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Size**: 569 samples x 30 real-valued numeric features (target: malignant = 212, benign = 357)
- **License**: CC BY 4.0

## How to Download / Load

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

Or via `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
```
