# Dataset: Concrete Compressive Strength (Task A2)

- **Source**: UCI Machine Learning Repository (ID: 165)
- **URL**: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Size**: 1,030 samples x 8 numeric inputs; target: compressive strength in MPa (~2–83)
- **License**: CC BY 4.0

## How to Download / Load

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
