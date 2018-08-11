***
**API Events**
***

There are **three** events called by BH you can listen to in your plugins.


**BountyCreateEvent**
This event is called when a bounty is about to be registered.
* **event.setCancelled(boolean)** - can be used to prevent the bounty from registering.
* **event.getBounty()** - returns the created bounty.
* **event.getCause()** - returns the creation cause: PLAYER, CONSOLE, AUTO_BOUNTY, PLUGIN.

**BountyChangeEvent**
This event is called 