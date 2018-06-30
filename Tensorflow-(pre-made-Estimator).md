pre-made Estimators包含四個步驟  
(如果想看Custom Estimator怎麼建置[Custom Estimators](https://github.com/killelder/Kled_MachineLearning_Note/wiki/Tensorflow-(Custom-Estimator)))  
# 1. 寫一個import data的function

```python
def input_fn(dataset):
    ...  # manipulate dataset, extracting feature names and the label
    return feature_dict, label
```
feature_dict是input data, label是ouput data  
  
# 2. 定義feature columns  
  
```python
# Define three numeric feature columns.
population = tf.feature_column.numeric_column('population')
crime_rate = tf.feature_column.numeric_column('crime_rate')
median_education = tf.feature_column.numeric_column('median_education',
                    normalizer_fn='lambda x: x - global_education_mean')
```
這邊應該是拿來定義??  

# 3. 建立 Estimator  
(這邊舉例先使用pre-made Estimator就是已經建置好的model)
```python
# Instantiate an estimator, passing the feature columns.
estimator = tf.estimator.Estimator.LinearClassifier(
    feature_columns=[population, crime_rate, median_education],
    )
```
  
# 4. Call training, evaluation 或是inference method  
下面就是一個使用estimator的train的方法  
```python
# my_training_set is the function created in Step 1
estimator.train(input_fn=my_training_set, steps=2000)
```
  
