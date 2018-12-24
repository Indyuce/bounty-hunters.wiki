## Creating a bounty
Any player with the permission `bountyhunters.add` can use the /bounty command to set a bounty onto someone's head. The sender has to specify the target name: `/addbounty <target> <reward>`.\
You can also do the exact same command even if the player already has a bounty on him, it will just increase the bounty by a certain amount and display a message in the chat again. This can be used by players to get someone else killed faster by other bounty hunters.\
\
If you have the `bountyhunters.immunity` permission node, players who do not have the `bountyhunters.immunity.bypass` perm node will not be able to set a bounty on you. This feature may be used by admins to prevent other players from setting bounties onto them.\
\
The bounty list can be accessed using `/bounties` which will open this GUI:\
![](https://i.imgur.com/qpzRzH4.png)\
## Bounty Menu
By hovering the different player heads in the GUI, you can see information about all the current bounties. You can see what the current reward is, how many players are currently **tracking** the bounty target. You can also determine by reading the first line, the creator of the bounty, if the bounty was created by a player or if the bounty was generated automatically due to an illegal kill.
![](https://i.imgur.com/fB3dmW0.png)\
\
This menu will also display some of your statistics, like your level, claimed/successful bounties, level progress, etc. You can see these stats by hovering the player head on the bottom left corner of the GUI. All the stats that are displayed there can also be accessed using placeholders.\
![](https://i.imgur.com/8i1ud4w.png)
## Tracking players
To make claiming bounties easier, players can start tracking bounty targets using the **Tracking Compass**. This compass can be bought for $1000 (can be edited) in the bounty menu and will stay in the player's inventory. It looks something like that:
![](https://i.imgur.com/lFlUHqj.png)\
\
This compass will indicate if you are in the same world as your target, and if you are, it will indicate the distance to your target, as well as the direction to follow to find him. Players with the `bountyhunters.untargetable` perm node can't be tracked down by other players except if they have the `bountyhunters.untargetable.bypass` perm node.\
\
You may configure the tracking compass in the main plugin config file. You can disable it and change its price and the format that is used to display the distance number decimals when used by players. Last but not least you can also change the delay players need to wait before targeting a new player. Setting this cooldown to 0 can be dangerous since the alert sent to the player being targeted can spam his chat & headphones if sent many times.\
![](https://i.imgur.com/6wFSiuK.png)