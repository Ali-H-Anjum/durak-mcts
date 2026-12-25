# Durak Rules

These are the only rules the engine implements. The number of players is the only setting.

## Setup
- 2 to 6 players (default: 4).
- 36-card deck, 6 through Ace. Ranks from low to high: 6, 7, 8, 9, 10, J, Q, K, A.
- Each player is dealt 6 cards.
- The bottom card of the deck is revealed. Its suit is the **kozyr** (trump).
- With 6 players, the last card dealt is revealed as kozyr and stays in that player's hand.
- The player holding the lowest kozyr attacks first. If nobody holds one, pick at random.
- The defender is the player to the attacker's left.

## Attacking
- The primary attacker opens with one or more cards of the same rank.
- After the primary attacker is done, any player except the defender may join at any time.
- After every card played or beaten, those players get another chance to add. The engine asks them one at a time in a random order.
- Added cards must match a rank already in the fight.
- The limit is 5 attack cards until the first pile goes to BAT, and 6 after that.
- The attack can never exceed what the defender has cards to answer.

## Defending
- Beat a card with a higher card of the same suit, or with a kozyr.
- A kozyr can only be beaten by a higher kozyr.
- **Passing:** before beating any card, the defender may add a card of the same rank and pass the attack to the player on their left. That player must have enough cards to face the whole attack.

## End of a fight
- **All cards beaten:** the cards go to the BAT pile. The defender attacks next.
- **Not all beaten:** other players may still add matching cards, within the attack limit. The defender picks up every card in the fight. The player to their left attacks next.

## Drawing
- Players draw back up to 6 cards while the deck lasts.
- Order: primary attacker, then the others in the order they first attacked, then the defender.
- A player who passed the attack counts as an attacker at the moment they passed.
- If passing brings the attack back to an earlier attacker, that player is the defender and draws last.

## End of game
- Once the deck is empty, a player with no cards is out and safe.
- If the player due to attack is out, the next player to the left attacks.
- The last player holding cards is the **durak**. If nobody is left holding cards, it is a draw.
