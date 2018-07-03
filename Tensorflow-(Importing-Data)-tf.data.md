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
