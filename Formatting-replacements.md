# DisplayItem format replacements
DisplayItem supports a set of replacement macros in different "format" configuration settings.

### Replacements available in all format settings:
* All of the vanilla [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) (using the & symbol instead of §).
* Any placeholder provided by the [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) plugin and supporting plugins. For example: %essentials_nickname% if Essentials is enabled in PAPI. (v2.4+)
### In-chat item label replacements (in _itemformat_):
* **%item%** - the name of the item being held by the player; determined in the following priority: displayname (custom anvil name), book name (if enabled), then item type name.
* **%itemtype%** - the bukkit material name for the item.
* **%amount%** - the amount of the item in the stack
* **%itemdisplayname%** - the "display name" of the item, or blank if it doesn't have one. (v2.4+)
* **%itemlocalizedname%** - the "localized name" of the item, or blank if it doesn't have one. (v2.4+)
### Written Book name replacements (if enabled, in _booknameformat_):
* **%booktitle%** - the title of the book given when signing it.
* **%bookauthor%** - the author of the book
* **%bookpages%** - the number of pages in the book, or blank if it has none. (v2.4+)
### Chat format override replacements (if enabled, in _format_):
* **%displayname%** - the displayname (formatted custom name) of the player sending the chat message
* **%message%** - the message text (after other replacements)
* **%username%** - the username of the player (v2.4+)
### Cooldown message replacements (if enabled, in _messages.cooldown_):
* **%cooldownms%** - the number of miliseconds used for the spam-detection threshold. (v2.4+)
* **%cooldown%** - the number of seconds used for the spam-detection threshold, rounded to the nearest 100th. (v2.4+)


## Notes:
If no item is being held, the item name should always default to "Air" with an amount of 1.

In versions 2.4+, any macro replacements can be used in any format configuration string with unavailable ones appearing blank. However, it is not recommended to use them outside of their designated format unless you must.

In versions 2.4+, adding "NF" to the end of any macro will strip formatting and colors that its replacement value contains.


