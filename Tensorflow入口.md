這邊會當作tensorflow的入口  
  
[機器學習快速上手Google視頻教學](https://developers.google.com/machine-learning/crash-course/prereqs-and-prework?hl=zh-cn)  
初始值很重要, 因為神經網路不是只有一個min  
理論上應該計算全部樣本的梯度, 但實際上只需要計算小型樣本的梯度效果一樣很好  
隨機梯度下降法 : 一次抽取一個樣本  
小批量梯度下降法 : 一次包含10-1000個樣本  
