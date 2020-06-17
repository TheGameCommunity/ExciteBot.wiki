# Usage

## User Commands
Any user can execute the following commands:

* `!online` - Shows you the users who are currently online
   * Alias: `!o`
* `!notify disable` - Disables notifications, you will not be notified when players are online
* `!notify continuous <true|false>` - Makes notifications more frequent, very spammy.
* `!notify frequency <Integer> <TimeUnit>` - Sets the minimum amount of time that must elapse before you are notified again (Default: 30 Minutes)
* `!notify threshold <Integer>` - Sets how many players must be online for you to be notified (Default: 3)
* `!register <Player>` - [Link an ExciteBots profile with your discord](https://github.com/Gamebuster19901/ExciteBot/wiki/Linking-your-ExciteBots-profile(s)-with-Discord)
* `!whois <Player|DiscordUsername> [Discriminator]` - Displays information about an ExciteBots profile, or the profiles the specified discord user has registered
   * Alias: `!wi`

## Admin Commands
Only the bot owner and users who have a role which has been registered as an administrator with the bot can execute the following commands:
* `!ban <DiscordUsername> <Discriminator> [Reason]` - Bans a user from using the bot permanently. They will no longer receive notifications.
* `!ban <DiscordUsername> <Discriminator> <Integer> <TimeUnit> [Reason]` - Bans a user from using the bot for the specified amount of time. They will not receive notifications while banned.
* `!banlist` Shows the list of banned users.
* `!pardon <DiscordUsername> <Discriminator>` - Unbans a user from using this bot
* `!restart` Restarts the bot.
* `!stop` - Turns off the bot. This should ONLY be used if the bot is spamming, or otherwise being disruptive.

## Operator Commands
Only the bot owner can execute these commands:
* `!backup` - Creates a backup of all data stored by the bot.
* `!role <add|remove> <role>` - Marks the specified role as an administrative role. Any user with this role can execute admin commands.







