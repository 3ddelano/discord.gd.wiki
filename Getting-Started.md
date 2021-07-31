# Getting Started

After the [installation](./Installation), add the `DiscordBot` node as a child to any node.
<br><img alt="create node window" src="https://cdn.discordapp.com/attachments/360062738615107605/870882234096300093/unknown.png" height="250" />

The scene tree should look like this
<br><img alt="the scene tree with the bot" src="https://cdn.discordapp.com/attachments/360062738615107605/870882778537926747/unknown.png" height="100" />

Now you can add a script to any node besides the `DiscordBot` node, here let's add the script to the Test node.

We need to setup the `DiscordBot` before logging in. This can be done at any point before calling the `.login()` on the `DiscordBot`

The compulsory requirement is the bot `TOKEN` which can be obtained from [Discord Developers](https://discord.com/developers/applications)
After setting the `TOKEN`, calling `.login()` will login the bot and establish a websocket connection to Discord.
<br><img alt="after connecting the signals" src="https://cdn.discordapp.com/attachments/360062738615107605/870896477776523294/unknown.png" height="150" />

If everything went well, the `DiscordBot` will emit the `bot_ready` signal.
Now you need to connect the signals which you want from `DiscordBot` to the Test node.
> Note: Godot doesn't support automatically adding static types for custom signals, so you need to add the types yourself.

<br><img alt="after connecting the signals" src="https://cdn.discordapp.com/attachments/360062738615107605/870898322410463242/unknown.png" height="150" />

That't it, you can connect the other signals too like `message_create` , `guild_create` , etc.




