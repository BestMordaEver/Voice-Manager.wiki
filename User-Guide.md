### Generic Discord permissions
All host permissions and commands work only in their room. 
If `moderate` permission is enabled, bot will give hosts "Move Members" Discord permission. This will allow them to kick people by rightclicking them and selecting "Disconnect".
If `manage` permission is enabled, bot will give hosts "Manage Channels" Discord permission. This will allow them to change channel name, capacity and bitrate by rightclicking on a channel and selecting "Edit Channel". Also, they will be able to delete their room prematurely by rightclicking on a channel and selecting "Delete Channel".

### Room commands
Most commands can only be executed by the room host. Here are some exceptions:
* `vm!room` - shows reservations, blocklist, muted and a list of available commands
* `vm!room invite` - creates an invite to the room and responds to a message with it. If you ping other users in this message, bot will send invites to them directly. If you're a room host, this will also add pinged users to reservations
* `vm!room host` - responds with the name of current room host

Host commands list:
* `vm!room rename <name>` - requires `rename` or `manage` permission, allows to change room name. This action is currently heavily ratelimited by Discord, so you won't be able to use it more than 2 times per 10 minutes. Users changing channel name manually is not ratelimited
* `vm!room resize <0-99>` - requires `resize` or `manage` permission, allows to change room capacity
* `vm!room bitrate <8-96>` - requires `bitrate` or `manage` permission, allows to change room bitrate
* `vm!room mute/unmute <user_mention>` - requires `mute` or `moderate` permission, restricts other users from speaking. Due to some limitations of Discord, muted user may 
* `vm!room blocklist add/remove/clear` - requires `moderate` permission, restricts other users from entering the channel
* `vm!room reservations add/remove/clear/lock` - require `moderate` permission, restricts entry to a room to ensure reservations. `vm!room reservations lock` will add everyone who's currently in the room to reservations, so if somebody leaves - nobody will be able to take their place
* `vm!room kick <user_mention>` - requires `moderate` permission, kicks users from your room. In of itself, this doesn't prevent that same user from re-entering the room
* `vm!room promote <user_mention>` - transfers all host privileges to another user

### Chat commands
Chat commands will only work if your room has companion chat. All chat commands are exclusive for host, except one:
`vm!chat` - show users who can see the chat, who is restricted from seeing the chat, muted users and available commands

Host commands list:
* `vm!chat rename <name>` - requires `rename` or `manage` permission, changes chat name. This action is currently heavily ratelimited by Discord, so you won't be able to use it more than 2 times per 10 minutes. Users changing channel name manually is not ratelimited
* `vm!chat hide <user_mention>` - requires `moderate` permission, restricts users from seeing the chat regardless of whether or not they are in the room
* `vm!chat show <user_mention>` - requires `moderate` permission, allows users to see the chat regardless of whether or not they are in the room. Ability to see the chat disappears once person enters end leaves the room
* `vm!chat mute/unmute <user_mention>` - requires `mute` or `moderate` permission, restricts users from typing in the chat
* `vm!chat clear [number_of_messages]` - require `manage` permission, clears all messages in the chat. If number of messages is specified - deletes that amount