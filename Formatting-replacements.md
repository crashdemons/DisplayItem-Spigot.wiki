# DisplayItem format replacements
DisplayItem supports a set of replacement macros in different "format" configuration settings.

### Replacements available in all format settings:
* All of the vanilla [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) (using the & symbol).
### In-chat item label replacements (in _itemformat_):
        **%item%** - the name of the item being held by the player; determined in the following priority: displayname (custom anvil name), book name (if enabled), then item type name.
        **%itemtype%** - the bukkit material name for the item.
        **%amount%** - the amount of the item in the stack
### Written Book name replacements (if enabled, in _booknameformat_):
        **%booktitle%** - the title of the book given when signing it.
        **%bookauthor%** - the author of the book
### Chat format override replacements (if enabled, in _format_)
        **%displayname%** - the displayname (formatted custom name) of the player sending the chat message
        **%message%** - the message text (after other replacements)
