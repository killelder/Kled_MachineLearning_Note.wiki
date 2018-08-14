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
  
**Labouchere系統原理**  
使用Labouchere系統需要設定目標，確定想贏得的金額，  
例如10元，然後把這10元拆解成5次的目標  
例如[1,2,3,2,2]  
如果把五個數字全部畫掉，那就代表已經完成目標  
每次投注都是第一個+最後一個數字的和  
這樣一定在這次獲利，那就可以一次畫掉兩個數字  
變成[2,3,2]  
但是如果輸的話，就要把輸掉的投注放在末尾  
假設這次輸了就會變成[2,3,2,4]  
持續持行上面的步驟，直到全部的五個數字畫掉就達成目標  
  
下面這段是Labouchere的code  
```python
import random
import time
import matplotlib
import matplotlib.pyplot as plt
from matplotlib import style

style.use("ggplot")

broke_count = 0

totalFunded = 0
totalEnding = 0

wins = 0
losses = 0

def Labouchere():
    global broke_count
    global totalFunded
    global totalEnding
    global wins
    global losses

    
    starting_funds = 1000

    totalFunded += starting_funds

    
    goal = 10
    system = [1,1,1,1,1,1,1,1,1,1]
    #system = [1,2,2,3,2]

    profit = 0

    current_funds = starting_funds

    wagerSizes = []
    plot_funds = []

    not_broke = True

    wins = 0
    losses = 0

    while profit < goal and not_broke:
        if len(system) > 1:
            size = system[0]+system[-1]
            wagerSizes.append(size)
            plot_funds.append(current_funds)

        else:
            size = system[0]
            wagerSizes.append(size)
            plot_funds.append(current_funds)


        if current_funds <= 0:
            not_broke = False
            broke_count += 1
            losses += 1

        elif current_funds - size <= 0:
            size = current_funds
            not_broke = False
            broke_count += 1

        dice = random.randrange(1,101)

        if dice < 51:
            losses += 1
            system.append(size)
            current_funds -= size
            profit = current_funds - starting_funds

        else:
            wins += 1
            current_funds += size
            profit = current_funds - starting_funds

            if profit != goal:
                try:
                    del system[0]
                    del system[-1]
                except:
                    pass

    wagerSizes.append(size)
    plot_funds.append(current_funds)

    totalEnding += current_funds

    s1.plot(wagerSizes)
    s2.plot(plot_funds)

    


f = plt.figure()
s1 = f.add_subplot(211)
s2 = f.add_subplot(212)

sample_size = 10000

for x in range(sample_size):
    Labouchere()

#print("Winners:",wins,"losers:",losses)
print(totalFunded, totalEnding)
print("Broke Percentage:", ((float(broke_count)/sample_size))*100.0)

plt.show()
```
  
但是我其實本來是要研究MCTs  
所以打算另外開一篇來講[MCTs](https://github.com/killelder/Kled_MachineLearning_Note/wiki/Monte-Carlo-Tree-Search(MCTs))  