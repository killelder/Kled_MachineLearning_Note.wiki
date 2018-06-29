pre-made Estimators包含四個步驟

1. 寫一個import data的function

```python
def input_fn(dataset):
    ...  # manipulate dataset, extracting feature names and the label
    return feature_dict, label
```