### Generic Discord permissions
All host permissions and commands work only in their room. 
If `moderate` permission is enabled, bot will give hosts "Move Members" Discord permission. This will allow them to kick people by rightclicking them and selecting "Disconnect".
If `manage` permission is enabled, bot will give hosts "Manage Channels" Discord permission. This will allow them to change channel name, capacity and bitrate by rightclicking on a channel and selecting "Edit Channel". Also, they will be able to delete their room prematurely by rightclicking on a channel and selecting "Delete Channel".

### Room commands
Most commands can only be executed by the room host. Here are some exceptions:
* `/room view` - shows reservations, blocklist, muted and a list of available commands
* `/room invite` - creates an invite to the room and responds to a message with it. If select the user in the command, bot will send invite to them directly. If you're a room host, this will also automatically add all required permissions for that user to connect
* `/room host` - responds with the name of current room host. If used by host - transfers host privileges to selected user

Host commands list:
* `/room rename` - requires `rename` or `manage` permission, allows changing room name. This action is currently heavily ratelimited by Discord, so you won't be able to use it more than 2 times per 10 minutes. Users changing channel name manually is not ratelimited
* `/room resize` - requires `resize` or `manage` permission, allows changing room capacity
* `/room bitrate` - requires `bitrate` or `manage` permission, allows changing room bitrate. Respects server boost status
* `/room mute/unmute` - requires `mute` or `moderate` permission, restricts other users from speaking or writing in your channel. Due to some limitations of Discord, muted user may be removed from the channel
* `/room block|unblock` - requires `block` or `moderate` permission, restricts or allows other users to enter the channel
* `/room lock|unlock` - requires `block` or `moderate` permission, restricts entry for everyone but the users in the room
* `/room hide/show` - requires `hide` or `moderate` permission, hides or reveals the channel
* `/room kick` - requires `kick` or `moderate` permission, kicks users from your room. In of itself, this doesn't prevent that same user from re-entering the room
* `/room password` - requires `password` or `moderate` permission, lets you setup a password that is required to enter your channel