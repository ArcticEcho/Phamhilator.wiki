## Normal User Commands

 - **`commands`**: posts a link to this page.

 - **`status`**: prints each bot's error rate stats.

 - **`log stats`**: prints misc data about Yams network-wide post log (such as: log size, compression ratio, etc.).

 - **`local stats`**: prints local (internal) data transfer rates (between Yam/Pham/Gham).

 - **`remote stats`**: prints remote (external) data transfer rates (between Yam and remote clients).

## Privileged Users

 - **`search {post type} [{post property}:<search pattern>, ...]`**: searches Yam's network-wide post log using the supplied arguments (returns a maximum of 100 posts, or 500 if you have owner access).

 Post types:
  - **`answers`**
  - **`questions`**
  - **`all`**

 Post properties (with search pattern types):
  - **`body`**: regex.
  - **`title`**: regex.
  - **`score`**: numerical.
  - **`site`**: regex.
  - **`createdAfter`**: date.
  - **`createdBefore`**: date.
  - **`authorName`**: regex.
  - **`authorRep`**: numerical.
  - **`authorNetworkID`**: regex.

 Search pattern types:
  - **Regex**: A RegEx pattern must be supplied when searching a "regex" post property.
  - **Numerical**: Only the mathematical symbols: `<`, `>`, `<=` & `>=` accompanied with a single number (non-decimal) can be used with "numerical" post properties.
  - **Date**: A date (in ISO format UTC, i.e., `YYYY/MM/DDTHH:MMZ`) must be used when searching "date" post properties (time element is optional).

  Example: `@Yam search questions createdAfter:2015-08-29T08:00Z title:(?i)\bhelp me\b site:^stackoverflow\.com$ score:<0`

## Owner/ROs/Mods

 - **`stop`**: shuts down the bot.

 - **`add user`**: adds a new user to the privileged users list.

 - **`add remote client <name> <email address>`**: adds/authorises a new remote client (sends a new API key, plus the server's IP).