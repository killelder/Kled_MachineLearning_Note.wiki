如果看過 [前一篇](https://github.com/killelder/Kled_MachineLearning_Note/wiki/Kled's-FirePlace-Note)  
大致上了解了fireplace以後，  
這邊我們要來姊西看看play_full_game()裡面做了甚麼事情  
# 1. play_full_game()  
```python
def play_full_game() -> ".game.Game":
	game = setup_game()

	for player in game.players:
		print("Can mulligan %r" % (player.choice.cards))
		mull_count = random.randint(0, len(player.choice.cards))
		cards_to_mulligan = random.sample(player.choice.cards, mull_count)
		player.choice.choose(*cards_to_mulligan)

	while True:
		play_turn(game)

	return game
```
可以看到第一行是setup_game()，  
for player in game.players:，之後這段則是隨機抽牌跟一開始的選牌動作  
while True:，這邊就是每回合做的事情  
# 2. setup_game()  
```python
def setup_game() -> ".game.Game":
	from .game import Game
	from .player import Player

	deck1 = random_draft(CardClass.MAGE)
	deck2 = random_draft(CardClass.WARRIOR)
	player1 = Player("Player1", deck1, CardClass.MAGE.default_hero)
	player2 = Player("Player2", deck2, CardClass.WARRIOR.default_hero)

	game = Game(players=(player1, player2))
	game.start()

	return game

```
這邊看起來很簡單，決定好兩個牌組，決定好兩個角色，塞給Game就可以start了  
