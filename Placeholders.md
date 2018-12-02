BountyHunters supports PlaceholderAPI, which is a great & easy way to retrieve information from players to display them somewhere else, e.g on a sidebar information scoreboard.

## Level/Bounties Placeholders
Use `%bountyhunters_level%` to retrieve the player's level.\
Use `%bountyhunters_claimed_bounties%` to retrieve the amount of bounties the player has claimed.\
Use `%bountyhunters_successful_bounties%` to retrieve the amount of bounties that the player created and that were successfully claimed, either by him or by other players.\
![](https://i.imgur.com/aIU9hUc.png)\
\
Use `%bountyhunters_title%` to get the player's current title. As seen on the screenshot, this will return 'No Title' in red (by default, but can be edited) if the player has not chosen a title yet.\
![](https://i.imgur.com/J1gbpgG.png)\
## Specific Placeholders
Use `%bountyhunters_progress%` to get the player's level progress bar. The total amount of squares represent the amount of bounties that is needed to level up. The green squares represent the bounties that have already been successfully claimed.\
![](https://i.imgur.com/I5dMyeK.png)\
\
You can also get the amount of bounties the player currently has to claim before leveling up by using `%bountyhunters_before_level_up%` ; this placeholder would correspond to the amount of white squares in the previous placeholder.