[參考](https://github.com/c1mone/Tensorflow-101/blob/master/notebooks/5_Autoencoder.ipynb)  
概念可以從以下的圖來說明．可以看到有兩個部分 Encoder 以及 Decoder，而中間有一個重疊的 code layer  
模型輸入是從 Encoder 輸入，輸出則是 Decoder 輸出．而 Encoder 中有許多的 hidden layer (隱層)，其中節點數量是遞減的；相對應的 Decoder 則是遞增的．  
  
在這樣對稱的網路結構中，給定的訓練條件是輸出越接近輸入越好，  
訓練的過程用 backpropagation 即可，而當訓練完成以後，我們把 Decoder 移除，只剩下 Encoder (包含 Code layer)．  
(這個行為是不是很像生成性對抗網路?)  

