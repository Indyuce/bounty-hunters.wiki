## Bounty Commands
You can configure BountyHunters to perform commands whenever a player claims a bounty and whenever a player receives an automatic bounty. These commands can be configured in the config.yml config file.\
![](https://i.imgur.com/p0gbMv9.png)\
\
These commands support placeholders from **PlaceholderAPI**. Since these placeholders sometimes require a player to retrieve data from, you can define what player the plugin will get the data from. The commands in the `killer` list will retrieve placeholders from PAPI using the player who claimed the bounty, and the commands from the `target` list will retrieve the placeholders using the player that was actually killed (aka the bounty target).\
There are also two default placeholders if you do not have PlaceholderAPI installed: `%killer%` which returns the killer's name and `%target%` which returns the bounty target's name.
## Physical Rewards
Bounties can also drop physical items when claimed.\
![](https://i.imgur.com/FRlIWVb.png)\
You can fully disable that feature by toggling off the `enabled` option. You can add as many lines as you want. You need to specify each time the item material, amount and durability using this specific format: `<material>: <amount> <durability>`.\
\
Material IDs can be found here in the spigot javadocs (watch out, these are for 1.13 only): https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html **(You don't need to specify the item durability in 1.13)**
## Head Drop
When claiming a bounty, the head of the bounty target may drop. You can configure this feature in the main config file.\
![](https://i.imgur.com/t1JF1kd.png)\
You can also configure the chance for the head to drop when the bounty is claimed (in %). Setting it to 100 will always drop the target's head, setting it to 0 will disable the feature (you can also disable it by toggling off the `enabled` option).\
Don't forget to use `/mi reload` after you change anything in the config file. If you don't use this reload command, your changes will not be taken into account till the next server reboot.