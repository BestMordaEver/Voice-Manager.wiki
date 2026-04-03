## That's what open source is for, babey!

This guide assumes that you know the basics of hosting a bot and know what a token is.

## 1. Download and unpack latest release
Look here - https://github.com/BestMordaEver/Voice-Manager/releases

## 2. Take a look at config.lua file, edit it as you think fit.
* owners - user IDs, that have admin control over the bot. Allows the use of `/shutdown` and `/exec`. Add user by their ID like this - `["188731184501620736"] = true,`
* guildFeed - text channel, that bot will message every time it's invited to a server
* wakeUpFeed - text channel, that bot will message every time it's started up
* statsFeed - text channel, that bot will message every day with current bot stats
* stderr - text channel, that bot will message with errors it gets. If something goes wrong - I most likely won't be able to help without those messages
* heartbeat - if true, bot will attempt shutdown any time it detects no connection for prolonged periods
* dailyreboot - whether the bot will automatically shutdown after 24 hours. Only happens if there are no active users

## 3. Add your token
Token is stored in token.lua

## 3.5. (For Linux users) Install the sqlite3 package and initialize lit
For sqlite3, I used `apt-get install sqlite3` on Debian

For lit, I used the provided script `curl -L https://github.com/luvit/lit/raw/master/get-lit.sh | sh`. This will build lit in your `/usr/local/bin`

## 4. Initialize slash commands
In initSlash.lua, substitute id with bot ID and guild with guild ID that you want to have secret admin commands. If you want to customize where and how slash commands can be used, scroll to the very end and delete or paste lines of code as needed:

```lua
coroutine.wrap(function ()
	-- 1 enable all normal commands on all servers that host your bot
	print(CommandManager.overwriteGlobalCommands(commands[1]))

	-- 2 enable all normal commands on the server, id of which you pasted above
	print(CommandManager.overwriteGuildCommands(guild, commands[1]))

	-- 3 enable `/exec` and `/shutdown` on the server, id of which you pasted above
	for _,command in ipairs(commands[2]) do print(CommandManager.createGuildCommand(guild, command)) end

	-- 4 remove all slash commands for the bot on all servers that host it
	print(CommandManager.overwriteGlobalCommands({}))

	-- 5 remove slash commands (including `/exec` and `/shutdown`) for the bot on the server, id of which you pasted above
	-- only affects commands created via 2 and 3
	print(CommandManager.overwriteGuildCommands(guild, {}))
end)()
```

Save the file and run the script

On Windows:
```bash
cd /d c:\path\to\project\VoiceManager
..\luvit.exe initSlash.lua
```

On Linux:
```sh
cd /path/to/project/VoiceManager
luvit initSlash.lua
```

## 5. Run bot.lua via luvit
On Windows:
```bash
cd /d c:\path\to\project\VoiceManager
..\luvit.exe bot.lua
```

On Linux:
```sh
cd /path/to/project/VoiceManager
luvit bot.lua
```