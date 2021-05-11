## That's what open source is for, babey!

This guide assumes that you know the basics of hosting a bot and know what a token is.

## 1. Download and unpack latest release
Look here - https://github.com/BestMordaEver/Voice-Manager/releases

## 2. Take a look at config.lua file, edit it as you think fit.
* owners - user IDs, that have admin control over the bot. Allows the use of `vm!shutdown` and `vm!exec`
* guildFeed - text channel, that bot will message every time it's invited to a server
* wakeUpFeed - text channel, that bot will message every time it's started up
* statsFeed - text channel, that bot will message every day with current bot stats
* stderr - text channel, that bot will message with errors it gets. If something goes wrong - I most likely won't be able to help without those messages
* heartbeat - an automatic shutdown whenever bot becomes unresponsive. If set to true, bot will attempt to edit a message every minute and will shutdown if it fails five times in a row. If no, will ignore next two settings
* heartbeatChannel - text channel that contains the heartbeat message from the bot
* heartbeatMessage - any message, previously sent by the bot
* dailyreboot - whether the bot will automatically shutdown after 24 hours. Only happens if there are no active users
* sendStats - **🔴!set this to false!🔴**

## 3. Add your token
Token is stored in token.lua. You can ignore the pastebin token if you don't plan to use message logging.
## 4. To run the bot, run bot.lua via luvit
On Windows: 
`cd /d c:\path\to\project\VoiceManager
..\luvit.exe bot.lua`

On Linux:
`cd /path/to/project/VoiceManager
../luvit bot.lua`
