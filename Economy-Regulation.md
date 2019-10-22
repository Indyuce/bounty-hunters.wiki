## Taxes
In order to prevent your players from abusing bounties, you may use taxes to make them think twice before creating/removing a bounty. Using the config, you may configure a set percentage of the reward that will be taken whenever a player either creates a bounty, adds money to someone's bounty or takes off the money he had put on someone's head.

```
bounty-tax:
    # Tax taken when creating a bounty (to fight abuse).
    # In % of the money reward. Must be between 0 and 100.
    bounty-creation: 15
    
    # Tax taken when a player removes the bounty he set.
    # Default is 17.8% because it corresponds to 30% of the
    # initial amount when taking into account bounty creation tax
    bounty-removal: 17.8
```

## Minimum/maximum reward
Using this config option, you can decide the minimum and maximum amount of money a player can add to a bounty.
```
# Min and max bounty rewards.
# Set max to 0 to remove the max restriction.
min-reward: 0
max-reward: 0
```

## Cooldowns
There are two types of cooldown you can setup to prevent your players from spamming the chat. 
```
# Time players have to wait to do /bounty twice.
# In seconds.
bounty-set-restriction: 120
```
You can also choose the amount of time players need to wait before targeting again another player using the bounty menu. First of all, you can choose the amount of time players need to wait before either creating a bounty or adding extra money to a player's bounty.
```
# Player tracking lets player use a tracking compass to hunt
# down their bounty target. On the one hand, it gives an
# advantage to the hunters because they can find the player, but
# it also lets the target know how many players are tracking him.
player-tracking:
    ...
    # Cooldowns players need to wait before tracking a player.
    cooldown: 240
```