# Managing Bounties
You may use the `BountyManager` class to register/unregister bounties or to simply check existing bounties. You can access the class instance using`BountyHunters.getInstance().getBountyManager()`
## Creating & registering a bounty
To create a bounty, you have to use the `Bounty` constructor.\
`Bounty bounty = new Bounty(creator, target, reward)`
* creator - OfflinePlayer
* target - OfflinePlayer
* reward - Double

To register the bounty, `bountyManager.registerBounty(bounty)`. It'll trigger the **BountyCreateEvent**. To unregister a bounty, you need to use `bountyManager.unregisterBounty(bounty)`. The _Bounty_ class no longer has any register or unregister methods to reduce confusion and potential data glitches.

These methods both reset the bounty hunters. That means players hunting the bounty target will stop their hunt.
## Getting the list of active bounties
Use `bountyManager.getBounties()` to get a collection of all active bounties. Bounties are stored in a linked hash map, therefore that collection is ordered. You may translate it to an array list using `new ArrayList<Bounty>(bountyManager.getBounties())`
## Getting a bounty
You can use `bountyManager.getBounty(OfflinePlayer)` to get the bounty on a player.\
You will first have to check if there is any bounty on the player using `bountyManager.hasBounty(OfflinePlayer)` as the `getBounty(OfflinePlayer)` method will throw a NPE error if the player does **not** have any bounty on him.
***
# Managing Hunters
You may use the `HuntManager` class to check what player each player is hunting.\
You can access the class instance using `BountyHunters.getInstance().getHuntManager()`.
## Checking a player's target
First make sure the player is targeting someone using `huntManager.isHunting(OfflinePlayer)` which returns true if the player targets someone. You can then use `huntManager.getData(OfflinePlayer)` which returns the player's tracking data. This class instance is used to store the hunted player and to display the bounty compass particles.
## Setting a player's target
Use the method from the `Bounty` class to add a hunter to a bounty: `bounty.addHunter(OfflinePlayer)`. If you use `huntManager.setHunting(OfflinePlayer, OfflinePlayer)`, the bounty hunters list will not be updated and this will cause some glitches.
## Clearing a player's target
Use the method from the `Bounty` class to remove a hunter from a bounty: `bounty.removeHunter(OfflinePlayer)`. If you use `huntManager.stopHunting(OfflinePlayer)`, the bounty hunters list will not be updated.\
\
\
Data about hunters is stored twice in BountyHunters. If you don't use the methods from the `Bounty` class, you'll most likely only update one part of the data stored in BH, so make sure you use the methods from that class.\
Overall, the `HuntManager` class should be used for getters and the `Bounty` class for adders and setters.