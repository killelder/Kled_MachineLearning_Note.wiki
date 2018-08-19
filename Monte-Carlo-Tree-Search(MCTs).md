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
MCTs則定義了上述4種行為: select, expansion, simulation, back propagation  
(除此之外還定義了load跟save的功能)  
MCTs可以看成是一個會對env(game)做行為的一個訓練engine  
把實際遊戲的行為徹底切割放在game底下, 並把訓練的結果儲存再Node中  
而實作的詳細解說都在下面各function定義裡面  
```python
class MCTs(object):
    def __init__(self, game, **kwargs):
        """
            import game and node
            game is like an enviroment
            node is like an information list
        """
        self.game = game
        self.node = Node(game.current_state,game.possiblemove)
        
    def load_node(self,path):
        self.node = pickle.load(open(path, "rb"))
        pass
    
    def save_node(self,path):
        with open(path, 'wb') as output:
            pickle.dump(self.node, output, pickle.HIGHEST_PROTOCOL)
    
    def select(self):
        """
            select by Value UCT formula
            and action to game to next state
            return selected node
        """
        tempnode = None    
        maxscore = -999
        next_action = None
        for i in range(len(self.node.children)):
            cvalue = self.node.children[i].reward + pow(2*math.log(self.node.visits)/self.node.children[i].visits,0.5)
            if self.node.children[i].reward + pow(2*math.log(self.node.visits)/self.node.children[i].visits,0.5) > maxscore:
                maxscore = cvalue
                tempnode = self.node.children[i]
                next_action = i
        self.game.next_state(next_action)
        return tempnode

    def expansion(self):
        """
            combine simulation and back propagation in expansion
            1. choose one unselected child ==> add child into children
            2. simulation
            3. back_propagtion
        """
        next_action = 0
        for i in range(len(self.node.possiblemove)):
            if i not in self.node.children:                
                next_action = i
                break
        next_state, next_possiblemove = self.game.next_state(next_action)
        new_node = Node(next_state,next_possiblemove,self.node)
        
        self.node.children[next_action] = new_node
        self.node = new_node
        reward = self.simulation()
        self.back_propagation(reward)
    
    def simulation(self):
        """
            random choose action till game terminal
        """
        tempnode = self.node
        while self.game.terminal != True:
            next_action = random.randint(0,len(tempnode.possiblemove)-1)
            next_state, next_possiblemove = self.game.next_state(next_action)
            tempnode = Node(next_state,next_possiblemove,tempnode)
        return self.game.reward
    
    def back_propagation(self,reward):
        """
            iteration update node till no parent
        """
        while self.node.parent!=None:
            self.node.reward += reward
            self.node.visits += 1
            self.node = self.node.parent
        pass
    
    def mct_simulation(self):
        """
            select till possiblemove number != children number select
            game.terminal ==> finished one train loop
            return 0 ==> have a best choice
            return 1 ==> finish expansion
        """
        
        if self.game.terminal:
            #print("select simulation best way")
            #print(self.game.state_history)
            self.back_propagation(self.game.reward)
            return 0
        elif len(self.node.possiblemove) == len(self.node.children):
            self.node = self.select()
            return self.mct_simulation()
        elif len(self.node.possiblemove) > len(self.node.children):
            self.expansion()
        
        return 1
        
```
  
### Node Class
最後是node
裡面包含幾個node會有的屬性  
visit : 訪問過的次數  
reward : 總共visit過的total reward  
state : 現在是在甚麼狀態  
children : 子節點  
parent : 母節點 
possiblemove : 接下來可以做的行動  
Node包含了各種information, 但沒有任何function  
把最初始的母節點儲存下來的話就等於儲存了整個MCT Tree的information  
```python
class Node():
    """
        only record Node information
    """
    def __init__(self, state=None, possiblemove=None, parent=None):
        self.visits=1
        self.reward = 0.0    
        self.state = state
        self.children = dict()
        self.parent=parent 
        self.possiblemove = possiblemove
```

寫完MCTs以後, 發現自己的架構跟其他人又有點不太一樣  
我覺得這就是物件導向的魅力, 同樣的功能可以有很多不同的表示方法  
也許有一個最好的方式, 但我覺得可以依照自己的想法去寫出自己的物件才能讓自己運用自如  
所以建議大家可以參考過後, 還是寫出屬於自己的MCTs  
  
# 後記  
從MCTs裡面的評價公式可以看到  
ri = vi + C*(ln(N)/ni)^(0.5)  
由於你的visit項必定會是正的, 如果你的最佳game final reward < 0的話,  
那麼可以想像的到, 最後dominate的必定是你的visit項,  
也就是即使你最佳解的分數會比較低, 但因為有某一個選項visit的很少次,  
仍然會選那個很差的選擇,  
那麼如果把reward加的很大又如何呢?  
則過去的行為會過度dominate(也就是過去選過一次還不錯的分數, 雖然不是最佳解(可能是靠近最佳解的解),  
但會使得MCTs很難修正過去的行為,  
所以最好的情況可能是讓MCTs出現最佳解的reward = 0(這個不太確定是否是100%這樣)  