## Default setup
### Invite
Invite the bot using [this link](https://discordapp.com/api/oauth2/authorize?client_id=601347755046076427&permissions=298855504&scope=bot). This will enable all bot functions, some of which you may never use (mainly granular user permissions). You can find explanation on how bot uses each permission below.

### First lobby
Type `vm!lobbies add <channel_name>` in your guild's text channel, replace `channel_name` with the name of the channel that you want to make a lobby. Join this channel to verify that it's registered - it should create a new voice channel (a room) and move you to it. Bot will also copy lobby's capacity to the room. This is the basic functionality of Voice Manager.

### Changing lobby settings
To change lobby settings, `vm!select <lobby_name>` first, then use other commands. If you want to see all current lobby settings, type `vm!lobbies`.

### Default room names
If you're not impressed with default "username's room" room names, you can change them using `vm!lobbies name <new_name>`. You can include several `%combos%` in your template to make it dynamic and adjust to every user:
* `%name%` - user's name
* `%nickname%` - user's nickname (name is used if nickname is not set)
* `%name's%`, `%nickname's%` - corresponding combo with **'s** or **'** attached (difference between **Riddles's** and **Riddles'**)
* `%tag%` - user's tag (for example **Riddles#2773**)
* `%game%` - user's currently played or streamed game (**no game** if user's not playing anything)
* `%counter%` - room position. Keeps rooms ordered. [Here's what it looks like](https://i.imgur.com/yzUfFoV.gifv).
* `%rename%` - blank by default, but interacts with `vm!room rename`

### Category and capacity
By default, rooms will appear in the same category as the lobby and make room's capacity the same to what lobby has. You can change target category using `vm!lobbies category <category_name>` and customize capacity with `vm!lobbies capacity <0-99>`.

### Host permissions
There are several user commands, that room hosts can use to customize and moderate their rooms (user guide is [here](https://github.com/BestMordaEver/Voice-Manager/wiki/User-Guide). You can enable those commands using `vm!lobby permissions <permission_name> allow/deny`. List of permissions is:
* `rename` - allows use of `vm!room rename` and `vm!chat rename`
* `resize` - allows use of `vm!room resize`
* `bitrate` - allows use of `vm!room bitrate`
* `manage` - all of the above, plus gives host **Manage Channels** permission in their room
* `mute` - allows use of `vm!room mute/unmute` and `vm!chat mute/unmute`
* `moderate` - same as `mute`, plus gives host **Move Members** permission in their room, `vm!room kick`, `vm!room block/reserve` and `vm!chat hide/show`
Any control the bot gives, it gives over the room that the host is in. That control is revoked once they leave the channel.
If you want to activate everything, type `vm!lobbies permissions manage moderate allow`, this will give full set of privileges.

### Companion text chats
Bot can create text chats along with rooms. To enable them, select a lobby and type `vm!lobbies companions enable`. Those chats will be visible only to users, that are in the room, and will get deleted along their room. You can change default chat name and category using subcommands of `vm!companions`.

### Matchmaking lobbies
Matchmaking lobbies are a special type of lobbies, that move users to already existing channels. They will always respect channel capacity and reservations. You can create them with `vm!matchmaking add <channel_name>` and see existing matchmaking lobbies with `vm!matchmaking`.
Matchmaking lobbies have configurable modes of matchmaking (`vm!matchmaking mode <mode_name>`). Here's a list:
* `random` - selects a random available channel. This is the default mode
* `max` - selects a most filled channel
* `min` - selects a least filled channel
* `first` - selects the first available channel
* `last` - selects the last available channel
Matchmaking lobby will act differently depending on it's target, that's selected with `vm!matchmaking target <target_name>`.
If target is a category, then lobby will select out of channels that are in this category. If there are no channels available, then user is disconnected from the lobby. By default, matchmaking lobby target is its category.
If target is a normal lobby, then matchmaking lobby will select out of that lobby's rooms. If there are no rooms available, then new room is created using target lobby's settings and user is moved there.

### Managed role
There are several features that rely on limiting what @everyone can do, for example private chats are invisible to @everyone and visible to members of the room. If this somehow doesn't work with your server's permissions setup, you can customize which role gets targeted, using `vm!server role <role_ping>`. Don't hesitate to contact me if you need help with this part of setup.

### User commands outside of rooms
You can enable use of user commands in normal voice channels. This can be done with `vm!server permissions`, which acts similarly to `vm!lobbies permissions`.

## Miscelanous
### Prefix
Default prefix is `vm!`, or you can always ping the bot. You can change the prefix with `vm!server prefix <new_prefix>`. Prefix is indifferent towards spaces, so both `vm!help` and `vm! help` are valid commands. Use this power for good. ~No you can't fit in the whole Bee Movie script, Discord still has 2000 symbols limit.~

### Name resolution
In all instance where bot requires any name (channel, lobby, category), bot ignores capitalization. This means that `vm!select funky place` will work for `Funky Place`, `fUnkY PLaCe` or `funky place` alike. You also can instead use ID instead of name if you have several channels with the same name.

### Limitations
Discord limits servers to have 500 channels at most, with 50 channels per category (no difference between voice and text channels). Bot will stop creating new channels if any of those caps is reached, so plan accordingly.
You can manually reduce that limit with `vm!server limit <0-500>`. This will artificially reduce the 500 channels cap to whatever amount you need.

## Permissions
Here's an extensive list of permissions that bot requires and explanations on what specific permissions do.

### Manage Roles
This permission is required to give hosts some of their privileges. You can safely disable this permission if you're not going to use permissions `manage` or `moderate`.

### Manage Channels
This permission is required to create new channels and manage them afterwards. Bot won't be able to function without this permission.

### Read Messages
S/E. Bot won't be able to function without this permission.

### Send Messages
S/E. Bot's functionality will be severely limited without this permission.

### Manage Messages
This permission is required to remove user's reactions on bot's help widget. This is required mostly for aesthetical purposes, disable at will.

### Add Reactions
This permission is required to create reactions on bot's help widget. You can select specific pages of help by specifying it's name (lobbies, matchmaking, other etc), disable at will.

### Connect
Strangely, this permission is required to manage voice channels. Bot may work unpredictably without this permission. It's also required for `reservations` and `blocklist` room commands to function

### Speak
This permission is required for `mute` room command to function.

### Move Members
This permission is required to move users into their rooms and also to give hosts with `moderate` permission ability to disconnect users.