***
### **API Events**
***

There are **three** events called by BH you can listen to in your plugins.

## **BountyCreateEvent** (cancellable)
This event is called when a bounty is about to be registered.
* **event.getBounty()** - returns the created `Bounty`.
* **event.getCause()** - returns the creation `BountyCause`: PLAYER, CONSOLE, AUTO_BOUNTY or PLUGIN.

## **BountyChangeEvent** (cancellable)
This event is called when a bounty's reward increases.
It can be triggered by a player using /bounty <player> when the target already has a bounty on him.
It can also be triggered by the auto bounty.
* **event.getBounty()** - returns the `Bounty` with the new reward.

## **BountyClaimEvent** (cancellable)
This event is called when a player claims a bounty.
* **event.getClaimer()** - returns the `Player` who claimed the bounty.
* **event.getBounty()** - returns the claimed `Bounty`.