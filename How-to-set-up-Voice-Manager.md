## Upgrade
If you don't really care about safety and just want new features, you can simply give the bot new permissions - manage roles, mute and deafen. Here, you're all set!

## Default setup
1. Invite the bot using [this link](https://discordapp.com/api/oauth2/authorize?client_id=601347755046076427&permissions=297798672&scope=bot) and accept all requested permissions
2. Learn the ID of a voice channel that you're gonna use as a lobby.
3. Type this command in any channel, visible to the bot: @Voice Manager register voice_channel_ID_here OR @Voice Manager register voice_channel_name_here

That's it, the bot should start working immediately! If you need, you can add several lobbies per server. Features include:
* creating new voice channels when users enter a lobby
* allowing those users to moderate their new channel (mute, deafen and disconnect other members, rename the channel, set connections limit)
* deleting the new voice channel when everybody leaves

## Minimalist setup
If you're not comfortable with bot having so many permissions, then just use [this link](https://discordapp.com/api/oauth2/authorize?client_id=601347755046076427&permissions=16780304&scope=bot) instead and repeat the other steps. This way you will deny your users moderation of their channels, but still get basic functionality.

## Paranoid setup
1. Just deny all permissions altogether ([this link](https://discordapp.com/api/oauth2/authorize?client_id=601347755046076427&permissions=0&scope=bot) should help)
2. Create a separate text channel, go to Edit Channel -> Permissions and allow the bot to read and write there
3. Create a separate category and voice channel in it, go to Edit Category -> Permissions and allow the bot to see the category, manage channels and move members (also manage roles, mute and deafen if you want to enable user's moderation features)
4. Learn the ID of a voice channel that you're gonna use as a lobby.
5. Type this command in a channel, visible to the bot: @Voice Manager register voice_channel_ID_here OR @Voice Manager register voice_channel_name_here


In this way you ensure that the bot physically won't be able to interact with anything unimportant for it's functioning.