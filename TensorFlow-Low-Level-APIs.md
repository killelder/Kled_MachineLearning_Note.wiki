# Tensor  
Tensor 是Tensorflow計算數據用的資料方式, 基本上就是矩陣向量  
Tensor的表達很重要, 因為常常會遇到資料流輸入輸出錯誤  
所以最好先弄清楚Tensor  
下面是各種張量shape  
```
3. # a rank 0 tensor; a scalar with shape [],
[1., 2., 3.] # a rank 1 tensor; a vector with shape [3]
[[1., 2., 3.], [4., 5., 6.]] # a rank 2 tensor; a matrix with shape [2, 3]
[[[1., 2., 3.]], [[7., 8., 9.]]] # a rank 3 tensor with shape [2, 1, 3]
```
  
# Tensorflow 運算  
  
下面是一個最簡單的 a + b的張量運算  
```
a = tf.constant(3.0, dtype=tf.float32)
b = tf.constant(4.0) # also tf.float32 implicitly
total = a + b
```
  
製造一個 0~1的random張量  
```
vec = tf.random_uniform(shape=(3,))
```
  
## 建立placeholder  
  
placeholder讓我們可以先定義好運算, 之後再填入數據  
```
x = tf.placeholder(tf.float32)
y = tf.placeholder(tf.float32)
z = x + y
print(sess.run(z, feed_dict={x: 3, y: 4.5}))
print(sess.run(z, feed_dict={x: [1, 3], y: [2, 4]}))
```

## 建立數據集  
  
想要創建迭代器的最簡單方法如下, 使用make_one_shot_iterator()  
每次get_next()都會往下一個矩陣走  
```
my_data = [
    [0, 1,],
    [2, 3,],
    [4, 5,],
    [6, 7,],
]
slices = tf.data.Dataset.from_tensor_slices(my_data)
next_item = slices.make_one_shot_iterator().get_next()
while True:
  try:
    print(sess.run(next_item))
  except tf.errors.OutOfRangeError:
    break
```
這邊看起來原本的矩陣形狀是[4,2], 因為要切片丟入, 必須使用[1,4,2]的形狀  
  
