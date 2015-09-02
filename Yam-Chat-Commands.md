## Normal User Commands

 - **`commands`**: posts a link to this page.

 - **`status`**: prints each bot's error rate stats.

 - **`log stats`**: prints misc data about Yams network-wide post log (such as: log size, compression ratio, etc.).

 - **`local stats`**: prints local (internal) data transfer rates (between Yam/Pham/Gham).

 - **`remote stats`**: prints remote (external) data transfer rates (between Yam and remote clients).

## Privileged Users

 - **`search log (questions|answers|all) (body|title|authorName|authorNetworkID|site) <regex pattern>`**: searches Yam's network-wide post log using the supplied arguments (returns a maximum of 100 posts).

  Example: `@Yam search log questions title (?i)\bhelp me\b`

## Owner/ROs/Mods

 - **`stop`**: shuts down the bot.

 - **`add user`**: adds a new user to the privileged users list.

 - **`add remote client <name> <email address>`**: adds/authorises a new remote client (sends a new API key, plus the server's IP).