這是目前我使用到的tensorflow的版本，這裡添加了一個叫做Eager mode，  
可以不用透過sess.run()就能得到值，這對debug來說確實是一大好處。  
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