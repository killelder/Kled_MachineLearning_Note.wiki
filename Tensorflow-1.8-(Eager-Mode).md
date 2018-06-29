這是目前我使用到的tensorflow的版本，這裡添加了一個叫做Eager mode，  
可以不用透過sess.run()就能得到值，這對debug來說確實是一大好處。  
但是在速度上還是graph mode比較快，
只需要在程式最一開始的地方加上  
```python
import tensorflow as tf
import tensorflow.contrib.eager as tfe
try:
    tfe.enable_eager_execution()
except:
    pass
```
這樣可以兼容eager mode 跟 graph mode  
  
當需要用eager execution在graph environment的時候只需要使用tfe.py_func，以下是範例
```python
def my_py_func(x):
    x = tf.matmul(x, x)  # You can use tf ops
    print(x)  # but it's eager!
    return x

with tf.Session() as sess:
    x = tf.placeholder(dtype=tf.float32)
    # Call eager function in graph!
    pf = tfe.py_func(my_py_func, [x], tf.float32)
    sess.run(pf, feed_dict={x: [[2.0]]})  # [[4.0]]
```