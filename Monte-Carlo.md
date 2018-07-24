[**參考Monte Carlo Python**](https://pythonprogramming.net/monte-carlo-simulator-python/)  
  
蒙地卡羅會根據任何當下情況，測試所有可能性，讓我們評估風險與收益  
  
下面這段code雖然跟MCT沒有直接關連，但還蠻有趣  
[**1%手續費使用隨機策略遲早會破產**](https://pythonprogramming.net/simple-bettor/?completed=/monte-carlo-dice-function/)  
這範例是使用隨機策略，然後每次被抽取1%手續費的案例  
當把wager_count加大(下注次數)  
最後會發現遲早會破產  
而使用如果輸錢double法，雖然賺的時候會賺比較多的，但是破產機率高出很多  
  
所以作者又試著找找看是不是有一個參數能夠承擔比較小的risk，同時又有不錯的profit  
[**Using Monte Carlo to find Best multiple**](https://pythonprogramming.net/using-monte-carlo-to-snoop/?completed=/analyzing-monte-carlo-results/)  
裡面根據起始金額10000，一次下注100，找到最好的參數是1.75(每次失敗就下注前一次的1.75倍)  
如果不同起始金額，或許又有不同的參數  
  
D'Alembert Strategy  
Labouchere System  
上面這兩個策略的解釋是根據這篇[中文連結](https://hk.saowen.com/a/6e29e0867174773cbcd2fddc51353a79236d5918b21cad5c6daf4c5494da4c47)  
看起來是擷取我看的這篇國外的blog的精華  
  
[更詳細的解釋Labouchere](http://www.rouletteonline.net/zh/%E8%BD%AE%E7%9B%98%E7%AD%96%E7%95%A5/labouchere-%E8%BD%AE%E7%9B%98%E6%8A%95%E6%B3%A8%E7%B3%BB%E7%BB%9F/)  
