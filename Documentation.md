> # Classes
* ### [DiscordBot](#class-discordbot)
* ### [Message](#Message)
* ### [User](#User)
* ### [Embed](#Embed)
* ### [Helpers](#Helpers)
> ##### Classes not explicitly mentioned are of type Dictionary

<br>
<br>


> # Class: DiscordBot
##### Inherits: [HTTPRequest](https://docs.godotengine.org/en/3.3/classes/class_httprequest.html)
```
The main Node which interacts with the Discord API.
```
* ## Description
  A Node with the ability to communicate with the Discord websockets and REST API. Uses HTTPRequest internally. Uses signals to communicate websocket events from Discord to Godot.

* ## Properties
  | Type       | Name        | Defaults | Description                                                                               |
  | ---------- | ----------- | -------- | ----------------------------------------------------------------------------------------- |
  | String     | TOKEN       | ""       | The token of the Discord Bot from Discord Developers                                      |
  | bool       | VERBOSE     | false    | If true, prints additional debug messages                                                 |
  | int        | INTENTS     | 513      | [See Gateway Intents](https://discord.com/developers/docs/topics/gateway#gateway-intents) |
  | User       | user        | null     | The bot's user account                                                                    |
  | Dictionary | application | {}       | partial bot's application                                                                 |
  | Dictionary | guilds      | {}       | Guilds mapped by their ids                                                                |
  | Dictionary | channels    | {}       | Text channels and DM channels mapped by their id                                          |
  

* ## Methods
  | Type          | Definition                                                   |
  | ------------- | ------------------------------------------------------------ |
  | void          | login()                                                      |
  | Message       | send(message: Message, content, options?: Dictionary)        |
  | Message       | edit(message: Message, content, options?: Dictionary)        |
  | Message       | reply(message: Message, content, options?: Dictionary)       |
  | Dictionary    | start_thread(message: Message, name: String, duration?: int) |
  | PoolByteArray | get_guild_icon(guild_id: String, size?: int)                 |
  | void          | set_presence(options: Dictionary)                            |

* ## Signals
  * bot_ready(bot: DiscordBot)
  * message_create(bot: DiscordBot, message: Message, channel: Dictionary)
  * message_delete(bot: DiscordBot, message: Dictionary)
  * guild_create(bot: DiscordBot, guild: Dictionary)
  * guild_delete(bot: DiscordBot, guild_id: String)

* ## Method Descriptions
  * #### login()
    Connects the bot to the Discord websocket gateway.


