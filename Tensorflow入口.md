這邊會當作tensorflow的入口  
  
有點幸運的是，Google推出了中文的教學了!!  
而且還有視頻跟語音  
所以這邊會重新在他中文文檔上面來做學習  
  
[機器學習快速上手Google視頻教學](https://developers.google.com/machine-learning/crash-course/prereqs-and-prework?hl=zh-cn)  
  
# 機器學習概念  
  
初始值很重要, 因為神經網路不是只有一個min  
理論上應該計算全部樣本的梯度，但實際上只需要計算小型樣本的梯度效果一樣很好  
隨機梯度下降法 : 一次抽取一個樣本  
小批量梯度下降法 : 一次包含10-1000個樣本  
  
如果梯度大小為 2.5，學習速率為 0.01，則梯度下降法算法會選擇距離前一個點 0.025做為下一個點。  
  
隨機梯度, 以大量數據而言，數據集通常包含數十億甚至數千億個樣本，實際上批量越大，出現冗餘的可能性越高  
一些些的冗餘有助於消除雜亂梯度，但超大批量所具備的預測價值往往不比大型批量高。  
  
# 先了解pandas  
一些pandas的用法  
感覺跟dict()操作很像  
```python
city_names = pd.Series(['San Francisco', 'San Jose', 'Sacramento'])
population = pd.Series([852469, 1015785, 485199])

pd.DataFrame({ 'City name': city_names, 'Population': population })
population / 1000.
np.log(population)

cities['Area square miles'] = pd.Series([46.87, 176.53, 97.92]) #隨時可以添加新的Series

cities.index
cities.reindex(np.random.permutation(cities.index)) #隨機排列

```  
  
# 泛化  
奧卡姆剃刀原則，盡可能的簡單  
找另外一批沒有訓練的，如果預測效果好，那麼可以滿意的確定這個模型具有泛化性  
要達成上面有三個假設  
1. 從分布中隨機抽取獨立同分布的樣本  
2. 分布是平穩的，不隨時間變化  
3. 始終從同一分布抽取樣本  
必須知道這些假設，然後密切關注各項指標，這樣違反了這些假設就能立刻知道  
  
# estimator API  
Google近幾年推出的高階API，能夠幫助新手更容易上手tensorflow  

