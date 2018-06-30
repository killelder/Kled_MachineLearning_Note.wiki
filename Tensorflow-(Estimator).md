pre-made Estimators包含四個步驟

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
  
自己自製Estimators  
Estimator主要核心function就是要實現training, evaluation, prediction  
如果想要hidden layers以一些特別的方式連結，此時就會使用custom Estimator  
如果想要計算獨特的metric，就使用custom Estimator  
如果想要針對特別的問題優化，就使用custom Estimator  
  
如果要custom Estimator，必須要所有的function都要自製  
1. Write an Input function
```python
def train_input_fn(features, labels, batch_size):
    """An input function for training"""
    # Convert the inputs to a Dataset.
    dataset = tf.data.Dataset.from_tensor_slices((dict(features), labels))

    # Shuffle, repeat, and batch the examples.
    dataset = dataset.shuffle(1000).repeat().batch(batch_size)

    # Return the read end of the pipeline.
    return dataset.make_one_shot_iterator().get_next()
```
  
2. Create feature columns
```python
# Feature columns describe how to use the input.
my_feature_columns = []
for key in train_x.keys():
    my_feature_columns.append(tf.feature_column.numeric_column(key=key))
```
  
3. Write a model function
```python
def my_model_fn(
   features, # This is batch_features from input_fn
   labels,   # This is batch_labels from input_fn
   mode,     # An instance of tf.estimator.ModeKeys
   params):  # Additional configuration
```
mode是指要training, predicting, or evaluating  
params是其他額外的參數，可以從premade Estimator來看看範例  
```python
classifier = tf.estimator.Estimator(
    model_fn=my_model,
    params={
        'feature_columns': my_feature_columns,
        # Two hidden layers of 10 nodes each.
        'hidden_units': [10, 10],
        # The model must choose between 3 classes.
        'n_classes': 3,
    })
```
這裡的params帶入了feature_columns, hidden node個數, output class個數  
  
總而言之要寫一個model function必須要包含  
> Define the model  
> Specify Predict, Evaluate, Train calculations  
  
3-1 Define the model  
model必須包含下面三種東西