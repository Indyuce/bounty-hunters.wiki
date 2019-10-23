## Bounty Commands
You can configure BountyHunters to perform commands whenever a player claims a bounty and whenever a player receives an automatic bounty. These commands can be configured in the config.yml config file.\
![](https://i.imgur.com/p0gbMv9.png)\
\
These commands support placeholders from **PlaceholderAPI**, however you may also use %player% which returns the player/sender (the one who claimed/created/increased the bounty) name or %target% which returns the bounty target name.\
Bounties can be placed either by players, or by the console (or by the auto bounty). Different sets of commands can be performed when the bounty creation/increase reason isn't the same.

## Head Drops
When claiming a bounty, the head of the bounty target may drop. You can configure this feature in the main config file. You may also choose the chance for a player head to drop whenever a bounty is claimed.
![](https://i.imgur.com/uGmpeKU.png)

Notice there are two different options there. The first one is to make one head drop on the floor whenever the bounty target is killed.

The //creator// option can be used to **give a player head to the bounty creator**. If the bounty creator is offline, or else if his inventory is full the moment the bounty is claimed, the head is saved and can be redeemed for free using ///redeembountyheads// whenever he wants. He will receive the player head instantly in his inventory if he has one free slot.