## 1. Assertion failed: Error sending request. See output window.
![Assertion failed: Error sending request. See output window. ](https://cdn.discordapp.com/attachments/360062738615107605/888284091777159179/unknown.png)

This error occurs when the Discord API doesn't accept the request because of some error checking. To see where the error is: Click on the output tab to the left of the Debugger tab.

![screen shot of the output tab where the error is explained](https://cdn.discordapp.com/attachments/360062738615107605/888284634553655346/unknown.png)

Here you can see the exact source of the error.

You will also get an error `code` in the output.

![screenshot of discord error code](https://cdn.discordapp.com/attachments/360062738615107605/888285049508724736/unknown.png)

You can see the meaning of this code here [Discord Status Codes](https://discord.com/developers/docs/topics/opcodes-and-status-codes#json-json-error-codes)

## 2. Missing Permissions
> This is displayed in the output window and by the Assertion failed error as above

![screenshot of missing permissions error](https://cdn.discordapp.com/attachments/360062738615107605/888286321662115850/unknown.png)

This error is due to missing permissions. For example if you try to send a message in a channel where the bot doesn't have SEND_MESSAGES permission.
The fix for this is very simple, you have to check that the bot has the necessary permissions before taking any action.
```GDScript
var perms = bot.permissions_in(message.channel_id)
if not perms.has('SEND_MESSAGES'):
    return

bot.send(message, "Yay! I can send messages")
```