# DisplayItem format replacements
DisplayItem supports a set of replacement macros in different "format" configuration settings.

### Replacements available in all format settings:
* All of the vanilla [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) (using the & symbol instead of §).
* Any placeholder provided by the [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) plugin and supporting plugins. For example: %essentials_nickname% if Essentials is enabled in PAPI. (v2.4+)
### In-chat item label replacements (in _itemformat_):
* **%item%** - the name of the item being held by the player; determined in the following priority: displayname (custom anvil name), book name (if enabled), then item type name.
* **%itemtype%** - the bukkit material name for the item held.
* **%amount%** - the amount of the item held in the stack
* **%itemdisplayname%** - the "display name" of the item, or blank if it doesn't have one. (v2.4+)
* **%itemlocalizedname%** - the "localized name" of the item, or blank if it doesn't have one. (v2.4+)
* **%amountE%** - the amount of the item held in the stack when 2 or more, blank otherwise (v2.4+)
* **%amountX%** - the amount of the item held in the stack when 2 or more followed by 'x' (like 32x), blank otherwise (v2.4+)
* **%Xamount%** - the amount of the item held in the stack when 2 or more prefixed by 'x' (like x32), blank otherwise (v2.4+)
* **%repaircost%** - The repair cost (anvil level cost) of the item, or 0 if there is no cost. (v2.7+)
* **%repaircostE%** - The repair cost (anvil level cost) of the item - blank if there is no defined cost (0 can be defined). (v2.7+)
* **%Rrepaircost%** - The repair cost (anvil level cost) of the item prefixed with "RC:" - entirely blank if there is no defined cost. (v2.7+)
### Written Book name replacements (if enabled, in _booknameformat_):
* **%booktitle%** - the title of the book given when signing it. (blank when missing)
* **%booktitleT%** - the title of the book given when signing it, displays the item typename when missing or blank. (v2.4.1+)
* **%booktitleU%** - the title of the book given when signing it, displays 'Untitled' when missing or blank. (v2.4.1+)
* **%bookauthor%** - the author of the book
* **%bookpages%** - the number of pages in the book, or blank if it has none - books generally have at least 1 page if they have been edited. (v2.4+)
* **%bookpagesX%** - the number of pages in the book suffixed with `P`, or blank if it has none - books generallyhave at least 1 page if they have been edited (v2.9.5+)
### Chat format override replacements (if enabled, in _format_):
* **%displayname%** - the displayname (formatted custom name) of the player sending the chat message
* **%message%** - the message text (after other replacements)
* **%username%** - the username of the player (v2.4+)
### Cooldown message replacements (if enabled, in _messages.cooldown_):
* **%cooldownms%** - the number of miliseconds used for the spam-detection threshold. (v2.4+)
* **%cooldown%** - the number of seconds used for the spam-detection threshold, rounded to the nearest 100th. (v2.4+)
* **%cooldownS%** - the number of seconds used for the spam-detection threshold, rounded up to the next whole second (v2.5+)
* **%cooldownremainderms%** - the number of miliseconds remaining of the spam-detection threshold since the last match. (v2.5+)
* **%cooldownremainder%** - the number of seconds remaining of the spam-detection threshold since the last match, rounded to the nearest 100th. (v2.5+)
* **%cooldownremainderS%** - the number of seconds remaining of the spam-detection threshold since the last match, rounded up to the next whole second. (v2.5+)

## Notes:
If no item is being held, the item name should always default to "Air" with an amount of 1.

In versions 2.4+, any macro replacements can be used in any format configuration string with unavailable ones appearing blank. However, it is not recommended to use them outside of their designated format unless you must.

In versions 2.4+, adding `PL` to the end of any macro will add one space to the left of the replacement if it is not blank, and adding `PR` to the end of any macro will add one space to the right of the replacement if it is not blank.  For example: `%amountXPR%%item%` can produce `32x Stick` or `Stick` (for 1), `%item%%XamountPL%` can produce `Stick x32` or `Stick` (for 1).


In versions 2.4+, adding `NF` to the end of any macro will strip formatting and colors that its replacement value contains. Note: this formatting suffix **must** appear last _after_ any other suffixes.

Replacement macro suffixes will **not** apply to PlacerholderAPI replacements.


