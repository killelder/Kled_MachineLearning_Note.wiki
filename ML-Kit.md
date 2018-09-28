(update to 2018/09/28, 不會繼續更新)  
Google推出ML Kit為了讓設計師可以更輕鬆的開發行動端的Machine Learning App  
  
主打三項功能  
**1. 不用會任何Machine Learning的專業知識**  
**2. API可以在雲端或本地端運算**  
**3. 開發者可以將現有的TensorFlow Lite上傳到Firebase, ML Kit會負責運行API**  
(TensorFlow Lite就是專門給手機運算的瘦身版本)  
  
但其實我打算看的是運算的資源怎麼在手機上處理的  
參考 [codelabs的TFlite](https://codelabs.developers.google.com/codelabs/tensorflow-for-poets-2-tflite/index.html?index=..%2F..%2Findex#2)  
參考 [TensorFlow Lite推廣深度解析](https://hk.saowen.com/a/0c050da5c5ffccb788e9386081a205d9a969fcb968b20df6038d65a7015af495)  
  
一開始終端設備會通過mmap以內存映射的形式, 將模型文件仔入客戶端內存中,  
其中包含了所有的Tensor, Operator, Buffer等信息,  
出於數據使用的需要, TensorFlow Lite會同時創建Buffer的只讀區域和分配可寫Buffer區域,  
這一部分稱為Kernel, 模型中的各個Tensor會被加載為TfLiteTensor的格式, 並集中存在TfLiteContext中,  
每個Tensor的指針都指向了內存中的只讀Buffer區域  
看到這裡以後我去google了一下, 發現Tensorflow Lite是針對預加載的Model做預測,  
並不是我想要看的online training, 所以暫時先到這邊不繼續研究了  

