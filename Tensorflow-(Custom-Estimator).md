自己自製Estimators  
Estimator主要核心function就是要實現training, evaluation, prediction  
如果想要hidden layers以一些特別的方式連結，此時就會使用custom Estimator  
如果想要計算獨特的metric，就使用custom Estimator  
如果想要針對特別的問題優化，就使用custom Estimator  
  
如果要custom Estimator，必須要所有的function都要自製  
# 1. Write an Input function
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
  
# 2. Create feature columns
```python
# Feature columns describe how to use the input.
my_feature_columns = []
for key in train_x.keys():
    my_feature_columns.append(tf.feature_column.numeric_column(key=key))
```
  
# 3. Write a model function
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
  
# 3-1 Define the model  
model必須包含下面三種東西  
> input layer  
> one or more hidden layer  
> output layer  
  
## input layer  
所以在model function第一行就call
```python
# Use `input_layer` to apply the feature columns.
    net = tf.feature_column.input_layer(features, params['feature_columns'])
```
把feature轉換成input  

## hidden layer  
hidden layer有豐富的API，提供convolution, pooling, dropout  
下面是google示範最簡單的hidden layer寫法
```python
# Build the hidden layers, sized according to the 'hidden_units' param.
    for units in params['hidden_units']:
        net = tf.layers.dense(net, units=units, activation=tf.nn.relu)
```
其中比較值得注意的是net這個變數, net這個變數其實是上一層layer  
所以這邊第一次iteration的時候要連接的是input layer  

## output layer
```python
# Compute logits (1 per class).
    logits = tf.layers.dense(net, params['n_classes'], activation=None)
```
  
# 3-2 Implement training, evaluation, and prediction  
接下來只差實現train(), evaluate(), predict()就可以完成model了  
train() -> ModeKeys.TRAIN  
evaluate() -> ModeKeys.EVAL  
predict() -> ModeKeys.PREDICT  
這邊提到說每一個function return的東西可以參照[EstimatorSpec](https://www.tensorflow.org/api_docs/python/tf/estimator/EstimatorSpec)  
(但詳細我還沒看懂這邊)  

## Prediction  
```python
# Compute predictions.
predicted_classes = tf.argmax(logits, 1)
if mode == tf.estimator.ModeKeys.PREDICT:
    predictions = {
        'class_ids': predicted_classes[:, tf.newaxis],
        'probabilities': tf.nn.softmax(logits),
        'logits': logits,
    }
    return tf.estimator.EstimatorSpec(mode, predictions=predictions)
```
在predict前, 一定要先train, trained model會存在model_dir  
當call predict function的時候, tf.estimator.EstimatorSpec就會吐出predictions這個dictionaries  
predictions有三個重要的pairs  
> class_ids : 這裡應該是指幾種output class id可以對應到它們的名稱之類的
> probabilities : 對應到該種類的機率  
> logit : raw data  
  
## Calculate the loss  
```python
# Compute loss.
loss = tf.losses.sparse_softmax_cross_entropy(labels=labels, logits=logits)
```
這邊看起來沒有教怎麼自定義loss function, 後續有更新會再更新連結  
只根據分類法給了一個內建的lossfunction  
  
## Evaluate  
當執行evaluate(), tf.estimator.EstimatorSpec會return loss and optionally more metrics  
Google這邊的例子只return accuracy  
```python
# Compute evaluation metrics.
accuracy = tf.metrics.accuracy(labels=labels,
                               predictions=predicted_classes,
                               name='acc_op')

metrics = {'accuracy': accuracy}
tf.summary.scalar('accuracy', accuracy[1])

if mode == tf.estimator.ModeKeys.EVAL:
    return tf.estimator.EstimatorSpec(
        mode, loss=loss, eval_metric_ops=metrics)
```
## Train  
```python
optimizer = tf.train.AdagradOptimizer(learning_rate=0.1)
train_op = optimizer.minimize(loss, global_step=tf.train.get_global_step())
if mode == tf.estimator.ModeKeys.TRAIN:
    return tf.estimator.EstimatorSpec(mode, loss=loss, train_op=train_op)
```
  
這篇裡面沒有教到如何客製Train, Predict, Optimize, Minimize, Evalute的方法  
後續我會再繼續研究  