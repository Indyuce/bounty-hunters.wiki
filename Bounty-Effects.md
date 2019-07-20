## Bounty Commands
You can configure BountyHunters to perform commands whenever a player claims a bounty and whenever a player receives an automatic bounty. These commands can be configured in the config.yml config file.\
![](https://i.imgur.com/p0gbMv9.png)\
\
These commands support placeholders from **PlaceholderAPI**, however you may also use %player% which returns the player/sender (the one who claimed/created/increased the bounty) name or %target% which returns the bounty target name.\
Bounties can be placed either by players, or by the console (or by the auto bounty). Different sets of commands can be performed when the bounty creation/increase reason isn't the same.
## Head Drop
When claiming a bounty, the head of the bounty target may drop. You can configure this feature in the main config file.\
![](https://i.imgur.com/t1JF1kd.png)\
You can also configure the chance for the head to drop when the bounty is claimed (in %). Setting it to 100 will always drop the target's head, setting it to 0 will disable the feature (you can also disable it by toggling off the `enabled` option).\
Don't forget to use `/mi reload` after you change anything in the config file. If you don't use this reload command, your changes will not be taken into account till the next server reboot.