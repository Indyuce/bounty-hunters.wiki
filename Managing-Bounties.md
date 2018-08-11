You may use the `BountyManager` class to register/unregister bounties or to simply check existing bounties.
## Creating & registering a bounty
To create a bounty, you have to use the `Bounty` constructor.
`Bounty bounty = new Bounty(creator, target, reward)`
* creator - OfflinePlayer
* target - OfflinePlayer
* reward - Double
To register the bounty, you can use `bounty.register()`. It'll trigger the **BountyCreateEvent**.

You may also use the `BountyManager#registerBounty(bounty)` method to register the bounty, but this will **not** call the event.

