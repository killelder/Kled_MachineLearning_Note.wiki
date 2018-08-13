[**參考**](http://mcts.ai/about/index.html)  
[**Introduction to Monte Carlo Tree Search**](https://jeffbradberry.com/posts/2015/09/intro-to-monte-carlo-tree-search/)  
[**待讀中文**](https://www.cnblogs.com/xmwd/p/python_game_based_on_MCTS_and_UCT_RAVE.html)  
  
MCTs可以分成四個steps  
MCTs有一個限制條件必須是非隨機，且雙方都能夠看到現在所有資訊(我猜想可能是這樣需要算比較少次，否則就要模擬更多次)  
這篇先照著這個限制的game來做發展  
  
# **Node Selection**  
根據Upper Confidence Bounds(UCB)公式來評估reward  
ri = vi + C*(ln(N)/ni)^(0.5)  
vi是估計價值，ni是visited times  N是母節點的visited次數  
C是可調參數  
(C ~= 2^0.5)  
  
## 1. Selection  
Starting at root node R, recursively select optimal child nodes (explained below) until a leaf node L is reached.  
從root開始選，然後一直從child node set選擇最好的child node，直到選到有一個節點沒有嘗試過所有的可能性，  
意即每個child node至少走過一遍，就結束Selection的動作  
  
## 2. Expansion   
If L is a not a terminal node (i.e. it does not end the game) then create one or more child nodes and select one C.  
如果還不是terminal點，那麼隨機選一個之前沒走過的 nodes，並加入tree裡  
  
## 3. Simulation  
Run a simulated playout from C until a result is achieved.  
後面隨機選擇，simulation直到Terminal node  
  
## 4. Backpropagation  
Update the current move sequence with the simulation result.  
update vi跟次數到之前經過的每個選擇過的節點上  
  
每個node包含兩個重要的資訊  
1. estimated value  
2. visited times  
  
但是如果action space很大，MCTs還是要花很多時間才能找到答案  
這時候可以利用  
A. Domain Knowledge : 應該是利用回放之前人類的行為，來幫助MCTs減少一些可能性  
B. Domain Independent : 主要在Simulation或者Tree的improve  
  
# 實現一個MCTs的python code  
會先將Game與MCTs分成兩個class，就是希望MCTs只注重在演算法，而不涉入任何Game的知識  
Game的class大概會長的如下形式  
Game也只是與MCTs的接口，真正Game相關的rule都會定義在State class與next_state裡面  

### Game Class  
```python
class Game(object):
    def __init__(self):
        self.current_state = None
        self.state_history = []
        self.current_player = 0
        self.terminal = -1
        self.legal_plays = []

    def start(self):
        # Returns a representation of the initial state of the game.
        # Do initializing
        return self.current_state

    def next_state(self, state, action):
        # Takes the game state, and the move to be applied.
        # Returns the new game state.
        # 1. Do action then change state
        # 2. Check Game End or not
        return self.current_state

```
  
### MCTs Class  
```python
class MonteCarlo(object):
    def __init__(self, game, **kwargs):
        # Takes an instance of a Board and optionally some keyword
        # arguments.  Initializes the list of game states and the
        # statistics tables and mother node
        self.node = []
        pass

    def load_node(self):
        # load 

    def select(self):
        # Calculate which is the best choice and select the action
        # feedback to game
        # go to next node
        pass

    def expansion(self):
        # random choose one possible action 
        # and do (random)simulation then back propagation and update to node
 
    def simulation(self):
        # Plays out a "random" game from the current position,
        # then updates the statistics tables with the result.
        pass
    
    def back_propagation(self):
        # update mother node till first node
        
```
  
這邊我想要跟blog寫得有些不一樣  
在之前我記得看過的MCTs還會有一個node的class  
裡面包含幾個node會有的屬性  
### node  
visit : 訪問過的次數  
reward : 總共visit過的total reward  
state : 現在是在甚麼狀態  
children : 子節點  
parent : 母節點  
但這樣看起來最初始的母節點儲存下來的話就等於儲存了整個MCT Tree  
```python
class Node():
    def __init__(self, state=None, parent=None):
        self.visits=1
        self.reward=0.0    
        self.state=state
        self.children=[]
        self.parent=parent 
        
    def add_child(self,child_state):
        child=Node(child_state,self)        
        self.children.append(child)
    
    def update(self,reward):
        self.reward+=reward
        self.visits+=1
    
    def fully_expanded(self):
        tried_children=[c.state for c in self.children]
        #print(self.state.possiblemove)
        if len(tried_children) == len(self.state.possiblemove):
            #print("FULLY_EXPAND!!")
            return True
        return False
```
所以我的MCTs加入save and load node的動作並且把board game加入  
利用pickle來save and load object  
```python
import pickle
class MonteCarlo(object):
    def __init__(self, board, **kwargs):
        # ...
        self.board = board
        self.node = Node()

    def savetree(self):
        with open('node', 'wb') as output:
            pickle.dump(current_node, output, pickle.HIGHEST_PROTOCOL)
```