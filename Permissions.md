# DisplayItem Permissions
DisplayItem supports the following permissions.

* `displayitem.reload` - allows using the reload command /direload (default: op)
* `displayitem.bypasscooldown` - allows bypassing the spam detection timer  (default: op)
* `displayitem.replace` - allows changing the replacement string to items in chat posts sent by the user (default: true)
* `displayitem.colorname` - allows items replaced in chat to display with a colorized name (default: true)
* `displayitem.calibrate` - allows users to configure DisplayItem with the experimental /dicalibrate command (default: op)
* `displayitem.share` - allows users to use the /shareitem command (note: requires additional permissions) (default: false) [v2.8+]
  * Note: /shareitem does not require `displayitem.replace` to post items (that is specific to using the in-chat replacement string), but other permissions like cooldown and colorname still apply to it.
* `displayitem.share.all` - allows users to use shareitem with no argument to post items in chat.  (default: false)
  * requires `displayitem.share` also to function
* `displayitem.share.other` - allows users to use shareitem on a user to post items in private. (requires `displayitem.share`) (default: false)
  * requires `displayitem.share` also to function



