# 1. Install  
首先直接進 [Fireplace github](https://github.com/jleclanche/fireplace) 下載  
然後執行  
> pip install .  
  
(如果你跟筆者一樣是打算在tensorflow spyder環境下使用記得先)  
> activate tensorflow  
> pip install .  
  
# 2. 測試一場card game  
根據 [creating a game](https://github.com/jleclanche/fireplace/wiki/4:-Creating-and-playing-a-Game) 裡面寫的  
```python
import sys

from fireplace import cards
from fireplace.exceptions import GameOver
from fireplace.utils import play_full_game


sys.path.append("..")


def test_full_game():
	try:
		play_full_game()
	except GameOver:
		print("Game completed normally.")


def main():
	cards.db.initialize()
	if len(sys.argv) > 1:
		numgames = sys.argv[1]
		if not numgames.isdigit():
			sys.stderr.write("Usage: %s [NUMGAMES]\n" % (sys.argv[0]))
			exit(1)
		for i in range(int(numgames)):
			test_full_game()
	else:
		test_full_game()


if __name__ == "__main__":
	main()
```
直接執行這段code應該就可以使用  
但我使用python3.6的時候會出現fromtimestamp(0)的錯誤  
這裡進去報錯的那行根據 [timestamp issue](https://github.com/home-assistant/appdaemon/issues/83)  
把
> datetime.fromtimestamp(0)  
改成  
> datetime.utcfromtimestamp(0)  
  
  
# 3. Update Card  
目前看起來fireplace沒有auto update card的機制，  
根據fireplace的描述，裡面的行為是依照 [CardDef.xml](https://github.com/HearthSim/hsdata)  
再透過 [python-hearthstone](https://github.com/hearthsim/python-hearthstone) parse出來的  
所以最好的方法就是利用git download CardDefs.xml (後面的patch![patch版本](https://imgur.com/a/d6NQbNE))

  
使用下面的方式則可以做搜尋卡片的動作  
但只會return Card IDs，不會return Card objects  
```python
import fireplace.cards
from hearthstone.enums import CardType

minions = fireplace.cards.filter(
	collectible=True,
	cost=3,
	type=CardType.MINION
)
```