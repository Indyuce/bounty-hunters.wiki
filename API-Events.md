## BountyCreateEvent (cancellable)
This event is called when a bounty is about to be registered.
* **event.getBounty()** - returns the created `Bounty`.
* **event.getCause()** - returns the creation `BountyCause`: PLAYER, CONSOLE, AUTO_BOUNTY or PLUGIN.
## BountyChangeEvent (cancellable)
This event is called when a bounty's reward increases.
It can be triggered by a player using /bounty <player> when the target already has a bounty on him.
It can also be triggered by the auto bounty.
* **event.getBounty()** - returns the `Bounty` with the new reward.
## BountyClaimEvent (cancellable)
This event is called when a player claims a bounty.
* **event.getClaimer()** - returns the `Player` who claimed the bounty.
* **event.getBounty()** - returns the claimed `Bounty`.
## HunterLevelUpEvent (2.1.1)
Called when a player levels up by claiming a bounty.
* **event.getPlayer()** - returns the player who leveled up.
## HunterTargetEvent (2.1.1)
Called when a player targets another player using the bounty list.
* **event.getPlayer()** - returns the hunter.
* **event.getTarget()** - returns the hunter target.