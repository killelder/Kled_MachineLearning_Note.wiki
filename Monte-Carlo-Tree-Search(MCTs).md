[**參考**](http://mcts.ai/about/index.html)  
[**待讀**](https://jeffbradberry.com/posts/2015/09/intro-to-monte-carlo-tree-search/)  
[**待讀中文**](https://www.cnblogs.com/xmwd/p/python_game_based_on_MCTS_and_UCT_RAVE.html)  
  
MCTs可以分成四個steps  
## 1. Selection  
Starting at root node R, recursively select optimal child nodes (explained below) until a leaf node L is reached.  
從root開始選，然後一直選擇最好的child node，直到最後到達分支底部  
  
## 2. Expansion   
If L is a not a terminal node (i.e. it does not end the game) then create one or more child nodes and select one C.  
如果還不是terminal點，那麼create a nodes and select  
  
## 3. Simulation  
Run a simulated playout from C until a result is achieved.  
後面隨機simulation直到結束  
  
## 4. Backpropagation  
Update the current move sequence with the simulation result.  
update 結果到之前經過的每個選擇過的節點上  
  
每個node包含兩個重要的資訊  
1. estimated value  
2. visited times  

# **Node Selection**  
根據Upper Confidence Bounds(UCB)公式來評估reward  
ri = vi + C*(ln(N)/ni)^(0.5)  
vi是估計價值，ni是visited times  N是母節點的visited次數  
C是可調參數  
  
但是如果action space很大，MCTs還是要花很多時間才能找到答案  
這時候可以利用  
A. Domain Knowledge : 應該是利用回放之前人類的行為，來幫助MCTs減少一些可能性  
B. Domain Independent : 主要在Simulation或者Tree的improve  
  
