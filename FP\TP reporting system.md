### Reporting False Positives

What does `@BotUsername fp` actually do?

1. Pham will add all the blacklisted terms found within the post to a site specific whitelist, with each term's score set to half that of the highest scoring blacklisted term found.

2. Pham then increments the score of each found whitelist term by 1.

### Reporting True positives

`@BotUsername tp` will cause Pham to,

1. Increment the score of each found blacklist term by 1,

2. Increment the score of each *not* found<sup>1</sup> whitelist term to,  
 `x = oldWhiteScore / oldBlackScore`  
 `newWhiteScore = x * (blackTermScore + 1)`

<br>

<sup>1: Remember, whitelist terms *are* site specific. Whereas blacklist terms apply network wide.</sup>
