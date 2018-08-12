You may use the `BountyManager` class to register/unregister bounties or to simply check existing bounties.
## Creating & registering a bounty
To create a bounty, you have to use the `Bounty` constructor.\
`Bounty bounty = new Bounty(creator, target, reward)`
* creator - OfflinePlayer
* target - OfflinePlayer
* reward - Double

To register the bounty, use `bounty.register()`. It'll trigger the **BountyCreateEvent**.\
You may also use the `BountyManager#registerBounty(bounty)` method to register the bounty, but this will **not** call the `BountyCreateEvent` event.
## Unregistering a bounty
To unregister a bounty, you can either use `Bounty#unregister()` or `BountyManager#unregisterBounty(Bounty)`.
## Getting the list of active bounties
Use `BountyManager#getBounties()` to get a collection of all active bounties.\
You can translate it to an array list using `new ArrayList<Bounty>(BountyManager#getBounties())`
## Getting a bounty
You can use `BountyManager#getBounty(OfflinePlayer)` to get the bounty on a player.\
You will first have to check if there is any bounty on the player using `BountyManager#hasBounty(OfflinePlayer)` because the `getBounty` method will throw an error if the player does **not** have any bounty on him.