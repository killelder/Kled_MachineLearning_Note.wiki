pre-made Estimators包含四個步驟

1. 寫一個import data的function

```python
def input_fn(dataset):
    ...  # manipulate dataset, extracting feature names and the label
    return feature_dict, label
```
feature_dict是input data, label是ouput data  
  
2. 定義feature columns  
  
```python
# Define three numeric feature columns.
population = tf.feature_column.numeric_column('population')
crime_rate = tf.feature_column.numeric_column('crime_rate')
median_education = tf.feature_column.numeric_column('median_education',
                    normalizer_fn='lambda x: x - global_education_mean')
```
這邊應該是拿來當input用的??  

3. 建立Estimator

```python
# Instantiate an estimator, passing the feature columns.
estimator = tf.estimator.Estimator.LinearClassifier(
    feature_columns=[population, crime_rate, median_education],
    )
```