## Default setup
### Invite
Invite the bot using [this link](https://discordapp.com/api/oauth2/authorize?client_id=601347755046076427&permissions=298855504&scope=bot). This will enable all bot functions, some of which you may never use (mainly granular user permissions). You can find explanation on how bot uses each permission below.

### First lobby
Register a lobby with `register` command. There are several ways to use this command, the most straightforward is `!vm register voice_channel_name`. Join this channel to verify that it's registered - it should create a new voice channel and move you to it. Bot will also copy lobby's capacity to the new channel. This is the most basic functionality of Voice Manager.

### Name templates
If you're not impressed with default "username's channel" channel names, you can change them using `template`. Syntax for using this command is `!vm template "lobby_name" new_template` (you need to include quotes). You can include several `%combos%` in your template to make it dynamic and adjust to every user. You can find the full list in `help template`.

One of the `%combos%` deserves to be highlighted. `%counter%` adds a unique index to the channel and keeps its order relative to other channels. [Here's what it looks like](https://i.imgur.com/yzUfFoV.gifv).

### Target category
By default, new channels will appear in the same category as the lobby. You can change that using `target`, command syntax is `!vm target "lobby_name" target_category_name` (you need to include quotes). target_category_ID can also be used interchangeably. You can also use server_ID instead, new channels will appear on top of all categories.

### Host permissions
You can give your users a lot of control over their channels using `permissions`. There are seven permissions in total that you can enable, each giving its own benefits. 
* `mute` - bot will give channel host "Mute Members" permission, that will allow them to server mute people in their channel.
* `deafen` - bot will give channel host "Deafen Members" permission, that will allow them to server deafen people in their channel.
* `disconnect` - bot will give channel host "Move Members" permission, that will allow them to kick people from their channel.
* `manage` - bot will give channel host "Manage Channels" permission, so they will be able to edit their channel name, capacity and bitrate, and lets hosts delete their channel prematurely. This also automatically allows use of all host commands.
* `name` - allows use of host command `name`.
* `capacity` - allows use of host command `capacity`.
* `bitrate` - allows use of host command `bitrate`.
Any control the bot gives, it gives over the channel that the host is in. That control is revoked once they leave the channel.
Syntax for command is `!vm permissions "lobby_name" permission_name [permission_name] on/off` (you need to include quotes).

### Channel amount limitations
Servers are restricted to not have more than 100,000 channels. You can limit that even more with `limitation`. Command syntax is `!vm limitation channel_limit`. 

## Miscelanous
### Prefix
Default prefix is `!vm`, or you can always ping the bot. You can change the prefix with `!vm prefix new_prefix`. ~No you can't fit in the whole Bee Movie script, Discord still has 2000 symbols limit.~

### Current settings
Most commands can reply you with current settings for any specific function. For example, `!vm prefix` will reply with your current prefix, and `!vm template "funky place"` will reply with the template on lobby, named "funky place".

### Widget
If you can't be bothered to enter the channel name or have to quickly affect a lot of channels, you can omit the name part completely and the bot will send a handy widget with reaction-buttons.

### Lowercase/uppercase resolution
In all instances where bot requires any name (channel, lobby, category), bot ignores capitalization. This means that `!vm register funky place` will work for `Funky Place`, `fUnkY PLaCe` or `funky place` alike.

### Name resolution
In all instance where bot requires any name (channel, lobby), you can instead use ID. This comes with the added benefit that you can affect several channels at the same time. For example, `!vm permissions "708697694109171805 708696562620039297 708696491916787782 708694305694285876" manage on` will turn on the `manage` permission on all listed channels.
The only partial exception is `target` command, where you can list only one category or server (since there can only be one target). `!vm target "708697694109171805 708696562620039297 708696491916787782 708694305694285876" 708701539887349762` still works.

## Permissions
### Manage Roles
This permission is required to give hosts some of their privileges. You can safely disable this permission if you're not going to use permissions `manage`, `mute`, `deafen` or `disconnect`.

### Manage Channels
This permission is required to create new channels and manage them afterwards. Bot won't be able to function without this permission.

### Read Messages
S/E. Bot won't be able to function without this permission.

### Send Messages
S/E. Bot's functionality will be severely limited without this permission.

### Manage Messages
This permission is required to remove user's reactions on bot's widget. You can safely disable this permission if you're not going to use bot's widget.

### Add Reactions
This permission is required to create reactions on bot's widget. You can safely disable this permission if you're not going to use bot's widget.

### Connect
Strangely, this permission is required to manage voice channels. Bot may work unpredictably without this permission. I don't know either, it's not even documented in api docs :\

### Mute Members
This permission is required to give hosts `mute` privilege. You can safely disable this permission if you're not going to use this permission.

### Deafen Members
This permission is required to give hosts `deafen` privilege. You can safely disable this permission if you're not going to use this permission.

### Move Members
This permission is required to give hosts `disconnect` privilege. You can safely disable this permission if you're not going to use this permission.