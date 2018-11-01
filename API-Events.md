## BountyCreateEvent (cancellable)
This event is called when a bounty is about to be registered. A bounty can be created by a player using the /bounty command, by a command block or the console using the same command, or by the auto bounty which sets a bounty onto whoever kills a player illegaly (illegaly = the killed player had no bounty on him, which makes it an illegal kill). Other plugins can use the PLUGIN bounty creation cause so they don't have to use any other creation cause that doesn't match.
* **event.getBounty()** - returns the created `Bounty`.
* **event.getCause()** - returns the creation `BountyCause`: PLAYER, CONSOLE, AUTO_BOUNTY or PLUGIN.
## BountyChangeEvent (cancellable)
This event is called when a bounty's reward increases, either because a player increased it manually using /bounty or because the auto-bounty increased a player's bounty.
* **event.getBounty()** - returns the `Bounty` with the new reward.
* **event.getCause()** - returns the `BountyChangeCause`: PLAYER or AUTO_BOUNTY.
## BountyExpireEvent (cancellable)
This event is called when a bounty expires, either because of an admin running /bounty remove or due to a player removing the bounty he created by right clicking the bounty item in the bounties list.
* **event.getBounty()** - returns the `Bounty` with the new reward.
* **event.getCause()** - returns the `BountyExpireCause`: ADMIN or CREATOR.
## BountyClaimEvent (cancellable)
This event is called when a player claims a bounty after killing the bounty target.
* **event.getClaimer()** - returns the `Player` who claimed the bounty.
* **event.getBounty()** - returns the claimed `Bounty`.
## HunterLevelUpEvent
Called when a player levels up by claiming a bounty (this event is always called after the claim event).
* **event.getPlayer()** - returns the player who leveled up.
* **event.getNewLevel()** - returns the new level (use `event.getNewLevel() - 1` to get the old one).
## HunterTargetEvent (cancellable)
Called when a player targets another player using the bounty list.
* **event.getPlayer()** - returns the hunter.
* **event.getTarget()** - returns the hunter target.