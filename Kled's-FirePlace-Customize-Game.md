如果看過 [前一篇](https://github.com/killelder/Kled_MachineLearning_Note/wiki/Kled's-FirePlace-Note)  
大致上了解了fireplace以後，  
這邊我們要來解析看看play_full_game()裡面做了甚麼事情  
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
所以看起來要變換角色跟牌組就是在這邊改變  

# 3. mulligan(換牌)  
這邊則是看起來沒甚麼好變的，除非選手想留的牌不同  
  
# 4. play_turn()  
```python
def play_turn(game: ".game.Game") -> ".game.Game":
	player = game.current_player

	while True:
		heropower = player.hero.power
		if heropower.is_usable() and random.random() < 0.1:
			if heropower.requires_target():
				heropower.use(target=random.choice(heropower.targets))
			else:
				heropower.use()
			continue

		# iterate over our hand and play whatever is playable
		for card in player.hand:
			if card.is_playable() and random.random() < 0.5:
				target = None
				if card.must_choose_one:
					card = random.choice(card.choose_cards)
				if card.requires_target():
					target = random.choice(card.targets)
				print("Playing %r on %r" % (card, target))
				card.play(target=target)

				if player.choice:
					choice = random.choice(player.choice.cards)
					print("Choosing card %r" % (choice))
					player.choice.choose(choice)

				continue

		# Randomly attack with whatever can attack
		for character in player.characters:
			if character.can_attack():
				character.attack(random.choice(character.targets))

		break

	game.end_turn()
	return game
```
play_turn這邊應該會有比較複雜的行為  
這邊的範例是會優先考量英雄是不是要用英雄能力->再決定出牌->再決定場上的character攻擊，  
但實際上player的行為先後順序是會有差的，所以action space可能會千變萬化  
如果要改變上面的行動方式，建議是必須要等到player明確說要end，或是真的沒辦法行動了才強制break  
而在那之前每次行動都要考慮所有可能的action space  
  
# 5. Customize-1(Creating own decks)  
所以這裡第一步驟要做的事情就是自組牌組  
自組牌組最好的方式應該是使用cards.filter  
```python
import fireplace.cards
fireplace.cards.filter(name="Wisp")
```
值得注意的是，在我找死亡騎士的英雄卡牌的時候竟然找不到  
但是CardDef.xml裡面還是有  
所以這裡我上網抄了牌組  
透過 [爐石透視鏡](http://gametsg.techbang.com/hs/) 的中英兌換  
然後搜尋各個ID組出了兩個牌組([deck1.txt deck2.txt](https://github.com/killelder/Kled_MachineLearning_Note))    
  
# 6. AI Training  
這裡的預想是這樣的，當我們在決定要下哪一張牌的時候會參考的資訊 : 過去到現在的所有資訊  
因此在這樣的預想下，我們應該會選擇使用RNN來帶入之前的任何資訊  
這些資訊包含了手牌、職業、打過的牌、場上的牌、做過的行為等等  
然而選牌組也是一個決策  
在選牌組的情況下可以使用蒙地卡羅法  

 