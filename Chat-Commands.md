##Term Commands:

The general structure of all term commands is as follows: `>>(add/del)-(b/w)-(a/qt/qb)-(lq/spam/off/name) (if w, term's site name) regex-term`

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

When adding/removing terms to/from the whitelist (`w`) the term's site must be specified (just before the term; being separated by a space), like so: `>>add-w-qt-spam stackoverflow.com (?i)buy super pills!`
 
<h2>Tag Commands:</h2>

 - `>>add tag (site, e.g., stackoverflow.com) (tag name) (optional: related meta discussion link. E.g., http://meta.stackoverflow.com/questions/0123456/blah-blah-blah)` adds a new tag for the specified site to the Bad Tag Definations.
 
 - `>>remove tag (site, e.g., stackoverflow.com) (tag name)` removes a tag from the specified site from the BTD.
 
<h2>FP/TP Commands:</h2>

The following commands all assume you're replying to a previous report.

 - `@BotUsername fp`  registers that the replied-to report was a false positive (which internally alters the score of the terms used to catch said post).
 
 - `@BotUsername tp` registers that the replied-to report was a true positive. 

 - `@BotUsername tpa` does the same as `tp` but also posts the report in the secondary (announcement) room.
 
<h2>Misc. Commands:</h2>

 - `>>status` prints the bot's current status.

 - `>>(stats/info)` prints information about the bot.
 
 - `>>(help/commands)` prints a link to this page.
 
The following commands assume you're replying to a previous report.

 - `@BotUsername (sanitise/sanitize/clean)` tells the bot to censor the report's title.
 
 - `@BotUsername (del/delete/remove)` tells the bot to delete report.
 
 - `@BotUsername (why/terms)` prints all the found terms (and their scores) of the report.
 
<br>

<h2>Owner Commands:</h2>

 - `>>start` starts (resumes) the bot.
 
 - `>>pause` pauses the bot.
 
 - `>>add user (user id, e.g., 0123456)` adds a new user to the command access list.

 - `>>threshold (percentage, e.g., 12.75)` sets the lower limit of the report accuracy percentage filter (do <i>not</i> include the percentage sign).
 
 - `>>kill-it-with-no-regrets-for-sure` tells the bot to shut down.

 - `>>full scan` enables/disables full scan functionality (answers detection, author rep/post score checks and question body checks). 

 - `>>set status enter-status-message-here` sets the bot's current status message (which printed by the `>>status` command).
 
<br>

 <sup><i>Note: all regexes <b>are</b> case sensitive.</i></sup>
