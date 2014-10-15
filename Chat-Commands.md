<h2>Term Commands:</h2>

 - `>>bqadd term (lq/spam/off/name) (regex term)` Adds a new regex term to the specified subfilter of the question blacklist (`lq` = low quality filter, `spam` = spam filter, `off` = offensive filter, `name` = username filter). 

 - `>>bqremove term (lq/spam/off/name) (regex term)` Removes a term from the specified subfilter of the question blacklist.
 
 - `>>wqadd term (lq/spam/off/name) (site, e.g., stackoverflow.com) (regex term)` Adds a new term to the specified subfilter of the question whitelist.
 
 - `>>wqremove term (lq/spam/off/name) (site, e.g., stackoverflow.com) (regex term)` Removes a term from the specified subfilter of the question whitelist.

 - `>>baadd term (lq/spam/off/name) (regex term)` Adds a new regex term to the specified subfilter of the answer blacklist. 

 - `>>baremove term (lq/spam/off/name) (regex term)` Removes a term from the specified subfilter of the answer blacklist.
 
 - `>>waadd term (lq/spam/off/name) (site, e.g., stackoverflow.com) (regex term)` Adds a new term to the specified subfilter of the answer whitelist.
 
 - `>>waremove term (lq/spam/off/name) (site, e.g., stackoverflow.com) (regex term)` Removes a term from the specified subfilter of the answer whitelist.
 
<h2>Tag Commands:</h2>

 - `>>add tag (site, e.g., stackoverflow.com) (tag name) (optional: related meta discussion link. E.g., http://meta.stackoverflow.com/questions/0123456/blah-blah-blah)` Adds a new tag for the specified site to the Bad Tag Definations.
 
 - `>>remove tag (site, e.g., stackoverflow.com) (tag name)` Removes a tag from the specified site from the BTD.
 
<h2>FP/TP Commands:</h2>

 - `@BotUsername fp` (Assuming you're replying to a previous report) registers that the replied-to report was a false positive (which internally alters the score of the terms used to catch said post).
 
 - `@BotUsername tp` (Assuming you're replying to a previous report) registers that the replied-to report was a true positive. 

 - `@BotUsername tpa` (Assuming you're replying to a previous report) does the same as `tp` but also posts the report in the secondary (announcement) room.
 
<h2>Misc. Commands:</h2>

 - `>>status` Prints the bot's current status.

 - `>>(stats/info)` Prints information about the bot.
 
 - `>>(help/commands)` Prints a link to this page.
 
 - `@BotUsername (sanitise/sanitize/clean)` (Assuming you're replying to a previous report) tells the bot to censor the report's title.
 
 - `@BotUsername (del/delete/remove)` (Assuming you're replying to a previous report) tells the bot to delete report.
 
<br>

<h2>Owner Commands:</h2>

 - `>>start` Starts (resumes) the bot.
 
 - `>>pause` Pauses the bot.
 
 - `>>add user (user id, e.g., 0123456)` Adds a new user to the command access list.

 - `>>threshold (percentage, e.g., 12.75)` Sets the lower limit of the report accuracy percentage filter (do <i>not</i> include the percentage sign).
 
 - `>>kill-it-with-no-regrets-for-sure` Tells the bot to shut down.

 - `>>full scan` Enables/disables full scan functionality (answers detection, author rep/post score checks and question body checks). 

 - `>>set status enter-status-message-here` Sets the bot's current status message (which printed by the `>>status` command).
 
<br>

 <sup><i>Note: all regexes <b>are</b> case sensitive.</i></sup>
