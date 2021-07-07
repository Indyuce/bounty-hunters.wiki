Players can level up by claiming a specific amount of bounties. When leveling up, players unlock new perks like death quotes which are displayed when players claim a bounty, or titles which are displayed on the hunter leaderboard. Players may also earn money the more they level up.
```
# Rewards given to players when they level up.
# Names in caps do not matter since they will not be
# displayed in-game, just make sure they're all different.

# Level max: 50

reward:

    # The player title is displayed in the bounty
    # leaderboard as well as when the player claims a bounty.
    # It can also be obtained using a placeholder.
    title:
        HEAD_HUNTER:
            format: 'Head Hunter'
            unlock: 1
        HEAD_COLLECTOR:
            format: 'Head Collector'
            unlock: 2
        EXPERIENCED_HUNTER:
            format: 'Experienced Hunter'
            unlock: 3
        ....

    # 'Bounty Animations' display a message in the chat
    # and play a particle effect around the killed player
    # when claiming a bounty.
    #
    # For no particle effect, remove the
    # 'effect: ..' line or leave it to NONE.
    #
    # For head hunting, the animation plays when killing
    # the player and collecting the head.
    #
    # You can access the bounty quote using a PAPI placeholder.
    animation:
        ....
        SHEEP:
            format: 'Watch as I turn him into a sheep!'
            unlock: 12
            effect: METAMORPHOSE
        GIT_GUD:
            format: 'Git gud'
            unlock: 15
            effect: FLAME_VORTEX
        CENA:
            format: 'You can''t see me!!'
            unlock: 20
            effect: METEOR
  
    # Commands sent when leveling up.
    commands:
        '1':
        - "say {player} reached level 1!"
        
    # Currency earned when leveling up.
    # Cash earned = <base> + ( <per-level> * <player level> )
    money:
        base: 50
        per-level: 6
        
# Bounties players need to claim to level up.
bounties-per-level: 5

```
This is most of the default levels.yml config file. Using the `reward` section, you can configure and add as many leveling items (death quotes/titles) as you'd like. One section corresponds to one leveling item. In order to setup a death quote/title, you need to specify the format (how it looks like in game) and the level at which players can unlock this item. Every leveling item has an ID (which corresponds to the config section name) which is only used internally, so it could be anything. Just make sure two items do not have the same ID, otherwise they will conflict with each other.

```
    ....

    # Commands sent when leveling up.
    commands:
        '1':
        - "say %player% reached level 1!"
        
    # Currency earned when leveling up.
    # cash earned = <base> + ( <per-level> * <player level> )
    money:
        base: 50
        per-level: 6
        
# Bounties players need to claim to level up.
bounties-per-level: 5
```

The `bounty-per-level` option corresponds to the amount of bounties players must claim in order to level up. The `commands` section lets you setup commands which will be performed by the console whenever a player levels up. These commands support PlaceholderAPI placeholders. The `money` section lets you configure the money earned by hunters when leveling up.\
![](https://i.imgur.com/CMqwX3Z.png)