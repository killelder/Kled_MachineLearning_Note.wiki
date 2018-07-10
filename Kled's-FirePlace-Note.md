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
所以最好的方法就是先利用git sync [CardDefs.xml](https://github.com/HearthSim/hsdata)  
後面的版號剛好可以對照現在爐石版本，確保是最新版本  
確保版本無誤後，  
```python
from hearthstone import cardxml
cardxml.load()
    cardxml.load_dbf()
    print(cardxml.cardid_cache[(None, 'enUS')][0]["AT_001"])
    print(cardxml.dbf_cache[(None, 'enUS')][0][2539])
```
  
使用下面的方式則可以做搜尋卡片的動作  
但只會return Card IDs，不會return Card objects  
```python
from hearthstone import cardxml
if __name__ == "__main__":
    cardxml.load()
    cardxml.load_dbf()
    print(cardxml.cardid_cache[(None, 'enUS')][0]["AT_001"])
    print(cardxml.dbf_cache[(None, 'enUS')][0][2539])
```
這兩個都會print出  
> Flame Lance  
  
只是搜尋卡牌的方式不同，後續可能會偏向使用load() card id的方式去read卡牌  
(後來看到在fireplace/cards/__init__.py就已經有做db, xml = cardxml.load()的動作了)  
也就是我們上面的cards.db.initialize()  
所以接下來想要深入看看test_full_game()裡面做了甚麼事情  
並且嘗試 [Customize our own game](https://github.com/killelder/Kled_MachineLearning_Note/wiki/Kled's-FirePlace-Customize-Game)  
