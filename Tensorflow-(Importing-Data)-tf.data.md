tf.data API 有兩個abstractions to Tensorflow:  
A. tf.data.Dataset 代表一系列的元素，每一個元素包含至少一個Tensor object，有兩種方式可以產生dataset  
A-1 Creating a source :  
```python
Dataset.from_tensor_slices()
```
A-2 Applying a transformation :  
```python
Dataset.batch()
```
B. tf.data.Iterator 提供了主要從dataset拿取元素的方法，returned by  
```python
Iterator.get_next()
```
會產生下一組Dataset。  
  
# Basic mechanics  
在開始input pipeline之前，必須先定義一個source，如果data已經在RAM上可以使用tf.data.Dataset.from_tensors()  
或 tf.data.Dataset.from_tensor_slices()  
如果要從disk上拿data建議使用tf.data.TFRecordDataset  
這時就可以使用tf.data.Dataset的所有function了(例如Dataset.batch())  
(整個Dataset function日後再研究)  

