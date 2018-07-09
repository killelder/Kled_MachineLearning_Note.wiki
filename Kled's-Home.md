Welcome to the Kled's Note wiki!  
(Update to 2018/07/09)  
  
這裡打算做為Machine Learning的筆記本，  
當然如果有source code也會放上來，  
目前打算做的一個計劃，  
利用 [**fireplace**](https://github.com/jleclanche/fireplace) 的 hearthstone simulator來做一個爐石機器人  
所以日後應該會出現一個頁面是介紹fireplace的API  
  
下面介紹如何建立一個簡單的tensorflow模型, 包括訓練, predict, 以及evaluate  
(因為是我在用的時候是TensorFlow 1.8.0版本)  
如果不知道的話可以看看自己的version  
```python
import tensorflow as tf
print("TensorFlow version: {}".format(tf.VERSION))
```
    
# 1. 在這裡我會先打開eager mode(這裡有誤, 打開後就不能共用graph mode)  
```python
from __future__ import absolute_import, division, print_function

import tensorflow as tf
import tensorflow.contrib.eager as tfe

try:
    tfe.enable_eager_execution()
except:
    pass
```
這個動作可以讓eager mode與graph mode同時都可以work  
  
# 2. import training data into tf.data.Dataset  
現在假設你已經從不管哪邊把features, label取出來以後  
我們接下來下一步就是要把data放進去model training  
tf.data提供很多API幫助我們直接把data取出來變成tf.data.Dataset  
例如 :  
```python
train_dataset = tf.data.TextLineDataset(train_dataset_fp)
train_dataset = train_dataset.skip(1)             # skip the first header row
train_dataset = train_dataset.map(parse_csv)      # parse each row
train_dataset = train_dataset.shuffle(buffer_size=1000)  # randomize
train_dataset = train_dataset.batch(32)

# View a single example entry from a batch
features, label = iter(train_dataset).next()
print("example features:", features[0])
print("example label:", label[0])
```
  
# 3. 建立model  
這裡可以利用keras來建立model  
```python
model = tf.keras.Sequential([
  tf.keras.layers.Dense(10, activation="relu", input_shape=(4,)),  # input shape required
  tf.keras.layers.Dense(10, activation="relu"),
  tf.keras.layers.Dense(3)
])
```

# 4. Train the model  
## Define the loss and gradient function  
```python
def loss(model, x, y):
  y_ = model(x)
  return tf.losses.sparse_softmax_cross_entropy(labels=y, logits=y_)


def grad(model, inputs, targets):
  with tf.GradientTape() as tape:
    loss_value = loss(model, inputs, targets)
  return tape.gradient(loss_value, model.variables)
```

## Create optimizer  
```python
optimizer = tf.train.GradientDescentOptimizer(learning_rate=0.01)
```

## 把上面的組成一個training loop  
1. iteration each epoch (每一輪訓練)  
2. 在一次epoch之內，所有的Dataset都要被iteration到  
3. make prediction and compare it, calculate the loss and gradients  
4. Use optimizer update  
5. keep track some stats for visualization  
6. repeat epoch  
  
```python
## Note: Rerunning this cell uses the same model variables

# keep results for plotting
train_loss_results = []
train_accuracy_results = []

num_epochs = 201

for epoch in range(num_epochs):
  epoch_loss_avg = tfe.metrics.Mean()
  epoch_accuracy = tfe.metrics.Accuracy()

  # Training loop - using batches of 32
  for x, y in train_dataset:
    # Optimize the model
    grads = grad(model, x, y)
    optimizer.apply_gradients(zip(grads, model.variables),
                              global_step=tf.train.get_or_create_global_step())

    # Track progress
    epoch_loss_avg(loss(model, x, y))  # add current batch loss
    # compare predicted label to actual label
    epoch_accuracy(tf.argmax(model(x), axis=1, output_type=tf.int32), y)

  # end epoch
  train_loss_results.append(epoch_loss_avg.result())
  train_accuracy_results.append(epoch_accuracy.result())
  
  if epoch % 50 == 0:
    print("Epoch {:03d}: Loss: {:.3f}, Accuracy: {:.3%}".format(epoch,
                                                                epoch_loss_avg.result(),
                                                                epoch_accuracy.result()))
```
# 5. Visualize  
可以使用TensorBoard，但也可以使用簡單的matplotlib來畫簡單的loss function和accuracy  
```python
import matplotlib as plt
fig, axes = plt.subplots(2, sharex=True, figsize=(12, 8))
fig.suptitle('Training Metrics')

axes[0].set_ylabel("Loss", fontsize=14)
axes[0].plot(train_loss_results)

axes[1].set_ylabel("Accuracy", fontsize=14)
axes[1].set_xlabel("Epoch", fontsize=14)
axes[1].plot(train_accuracy_results)

plt.show()
```
  
# 6. Evaluate  
```python
test_accuracy = tfe.metrics.Accuracy()

for (x, y) in test_dataset:
  prediction = tf.argmax(model(x), axis=1, output_type=tf.int32)
  test_accuracy(prediction, y)

print("Test set accuracy: {:.3%}".format(test_accuracy.result()))
```
  
# 7. Prediction  
```python
class_ids = ["Iris setosa", "Iris versicolor", "Iris virginica"]

predict_dataset = tf.convert_to_tensor([
    [5.1, 3.3, 1.7, 0.5,],
    [5.9, 3.0, 4.2, 1.5,],
    [6.9, 3.1, 5.4, 2.1]
])

predictions = model(predict_dataset)

for i, logits in enumerate(predictions):
  class_idx = tf.argmax(logits).numpy()
  name = class_ids[class_idx]
  print("Example {} prediction: {}".format(i, name))
```
