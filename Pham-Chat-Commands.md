*Currently under construction...*

##Term Commands:

The general structure of all term commands is as follows: `>>(add/del)-(b/w)-(a/qt/qb)-(lq/spam/off/name) (if w, term's site name) {regex-term}`

####Filter Types

 - `b` = blacklist.

 - `w` = whitelist.

####Post Type Filters

 - `a` = answers.

 - `qt` = question title.

 - `qb` = question body.

####Report Type Filters

  - `lq`= low quality filter.

  - `spam` = spam filter.

  - `off` = offensive filter.

  - `name` = username filter. 

When adding/removing terms to/from the whitelist (`w`) the term's site must be specified (just before the term; being separated by a space), like so: `>>add-w-qt-spam stackoverflow.com (?i)natural`

####Editing Terms

The `edit` command structure is the same as the `add` & `del` commands, but, the old and new term are separated by `¬¬¬`, for example,

 - `>>edit-b-qt-spam (?i)some-old-term¬¬¬(?i)some-new-term` this edits a blacklisted term belonging to the spam filter.

 - `>>edit-w-qt-lq stackoverflow.com (?i)another-old-term¬¬¬(?i)another-new-term` this edits a whitelisted term for the site `stackoverflow.com` which belongs to the low quality filter.

####Toggling With `auto`

Marking a term with the `auto` command will cause any report that is caught (with said term) to be automatically posted in the secondary room (which will also cause it to bypass the primary room). The `auto` command's structure is also the same as `add` and `del` term commands, but, this command also has an optional flag for persistence (by appending the `-p` flag).

For example,

 - `>>auto-b-qt-lq (?i)halp me` will **temporarily** (the change will be reverted with the next reboot) *toggle* (invert the boolean value) of the term's auto field (by default this field is set to `false`).
 
- `>>auto-b-qb-spam-p (?)buy now` will **save** the toggle (changes will *not* be lost after a reboot).

<br>

##Tag Commands:

 - `>>add-tag (site, e.g., stackoverflow.com) {tag name} (optional: related meta discussion link. E.g., http://meta.stackoverflow.com/questions/0123456/blah-blah-blah)` adds a new tag for the specified site to the Bad Tag Definations.
 
 - `>>del-tag (site, e.g., stackoverflow.com) {tag name}` removes a tag from the specified site from the BTD.
 
<br>

##FP/TP Commands:

The following commands all assume you're replying to a previous report.

 - `@BotUsername fp`  registers that the replied-to report was a false positive (which internally alters the score of the terms used to catch said post).
 
 - `@BotUsername tp` registers that the replied-to report was a true positive. 

 - `@BotUsername tpa` does the same as `tp` but also posts the report in the secondary (announcement) room.
 
<br>

##Misc. Commands:

 - `>>status` prints the bot's current status.

 - `>>info` prints an excerpt of the Home wiki page along with the names of all the owners.

 - `>>stats` prints miscellaneous statistical information about the bot.

 - `>>env` prints various hardware/software information about the current machine running Pham.

 - `>>log {report message ID}` prints a link to the requested log entry of the specified report.
 
 - `>>help` prints a link to this page.
 
The following commands assume you're replying to a previous report.

 - `clean` tells the bot to censor the report's title.
 
 - `del` tells the bot to delete report.
 
 - `why/terms` prints all the found terms (and their respective stats) of the report.

 - `ask` posts the report in all secondary rooms (to ask for clarification of the report's accuracy).

 - `log` prints a link to the log entry of the report.
  
<sup>*Note, some commands can also be combined. Such as: `tp why`, `tpa clean` & `fp del`.*</sup>

<br>

##Owner Commands:

 - `>>resume` resumes the bot (if paused).
 
 - `>>pause` pauses the bot.
 
 - `>>add-user (user id, e.g., 0123456)` adds a new user to the command access list.
 
 - `>>ban-user (user id, e.g., 0123456)` **permanently** bans a user from accessing *all* the bot's commands (this command is also **irreversible**).

 - `>>threshold (percentage, e.g., 12.75)` sets the lower limit of the report accuracy percentage filter (do *not* include the percentage sign).
 
 - `>>kill-it-with-no-regrets-for-sure` tells the bot to shut down.

 - `>>full-scan` enables/disables full scan functionality (answers detection, author rep/post score checks and question body checks). 

 - `>>set-status <enter status message here>` sets the bot's current status message (which printed by the `>>status` command).
 
<br>

 <sup><i>Note: all regexes <b>are</b> case sensitive.</i></sup>
