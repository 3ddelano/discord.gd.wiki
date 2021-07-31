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
## Description
  A Node with the ability to communicate with the Discord websockets and REST API. Uses HTTPRequest internally. Uses signals to communicate websocket events from Discord to Godot.

## Properties
  | Type       | Name        | Defaults | Description                                                                               |
  | ---------- | ----------- | -------- | ----------------------------------------------------------------------------------------- |
  | String     | TOKEN       | ""       | The token of the Discord Bot from Discord Developers                                      |
  | bool       | VERBOSE     | false    | If true, prints additional debug messages                                                 |
  | int        | INTENTS     | 513      | [See Gateway Intents](https://discord.com/developers/docs/topics/gateway#gateway-intents) |
  | User       | user        | null     | The bot's user account                                                                    |
  | Dictionary | application | {}       | Partial bot's application                                                                 |
  | Dictionary | guilds      | {}       | Guilds the bot is in mapped by their ids                                                  |
  | Dictionary | channels    | {}       | Text channels and DM channels the bot can access mapped by their ids                      |
  

## Methods
  | Type          | Definition                                                                               |
  | ------------- | ---------------------------------------------------------------------------------------- |
  | void          | [login()](#discordbot-login)                                                             |
  | Message       | [send(message: Message, content, options?: Dictionary)](#discordbot-send)                |
  | Message       | [edit(message: Message, content, options?: Dictionary)](#discordbot-edit)                |
  | Message       | [reply(message: Message, content, options?: Dictionary)](#discordbot-reply)              |
  | Dictionary    | [start_thread(message: Message, name: String, duration?: int)](#discordbot-start-thread) |
  | PoolByteArray | [get_guild_icon(guild_id: String, size?: int)](#discordbot-get-guild-icon)               |
  | void          | [set_presence(options: Dictionary)](#discordbot-set-presence)                            |

## Signals
  * bot_ready(bot: DiscordBot)
  * message_create(bot: DiscordBot, message: Message, channel: Dictionary)
  * message_delete(bot: DiscordBot, message: Dictionary)
  * guild_create(bot: DiscordBot, guild: Dictionary)
  * guild_delete(bot: DiscordBot, guild_id: String)

## Method Descriptions
* ### <a name="discordbot-login"></a>login()
    Connects the bot to the Discord websocket gateway.
    > Note: If you want to set `DiscordBot.INTENTS` to a custom value, set it before calling `DiscordBot.login()`
    > Note: The bot's `DiscordBot.TOKEN` must be set prior to calling `DiscordBot.login()`
    

* ### <a name="discordbot-send"></a>send(message: Message, content, options?: Dictionary) -> Message:
    Sends a message to the channel with the same id as message.channel_id
    
    #### @returns: Message, the new message

    | Type                     | Parameter | Description                                                                                                      |
    | ------------------------ | --------- | ---------------------------------------------------------------------------------------------------------------- |
    | Message                  | message   | The message from which to extract the channel_id                                                                 |
    | String     \| Dictionary | content   | If a String is passed then it is the message content, if a Dictionary is passed then it is the message additions |
    | Dictionary               | options   | Optional message additions                                                                                       |

    options: Dictionary
    ```GDScript
    {
        embeds?: Array of Embed,
        files?: Array of Dictionary(File)
        tts?: bool,
        allowed_mentions?: Dictionary (See [Allowed Mentions](https://discord.com/developers/docs/resources/channel#allowed-mentions-object)) ,
    }
    ```

    Dictionary(File): Dictionary
    ```GDScript
    {
        data: PoolByteArray, the raw bytes of the file,
        name: String, the name of the file with extension,
        media_type: String, the MIME type of the file
    }
    ```

    #### Examples
    Send only a text message
    ```GDScript
    # This function is called when the message_create signal is emitted
    func _on_DiscordBot_on_message_create(bot: DiscordBot, message: Message, channel: Dictionary):
        """
        Here the message, is the received message
        We pass the received message to bot.send(), so
        that it can get the channel_id of that message and send the new
        message to that same channel
        """
        bot.send(message, 'hello')
    ```
    
    Send only an embed 
    ```GDScript
    # Make a new embed
    var embed = Embed.new().set_description("Hello")

    bot.send(message, {"embeds": [embed]})
    ```

    Send multiple embed 
    ```GDScript
    # Make two embeds
    var embed1 = Embed.new().set_description("This is embed 1")
    var embed2 = Embed.new().set_description("This is embed 2")

    bot.send(message, {"embeds": [embed1, embed2]})
    ```

    Send a text message and an embed
    ```GDScript
    # Make a new embed
    var embed = Embed.new().set_description("Hello")
    
    bot.send(message, 'hello', {"embeds": [embed]})
    ```

    Send only a image file
    ```GDScript
    # Read the image file
    var file = File.new()
    file.open("res://icon.png", File.Read)
    
    # Get the raw bytes as a PoolByteArray
    var file_data = file.get_buffer(file.get_len())
    file.close()
    
    # Make the file object
    var file = {
        "data": file_data,
        "name": "godot.png",
        "media_type": "image/png"
    }

    bot.send(message, {"files": [file]})
    ```

    Send multiple files
    ```GDScript
    #...code here to get the file_data_1 and file_data_2 as PoolByteArray

    var file1 = {
        "data": file_data_1,
        "name": "file1.png",
        "media_type": "image/png"
    }
    
    var file2 = {
        "data": file_data_2,
        "name": "file2.png",
        "media_type": "image/png"
    }

    bot.send(message, {"files": [file1, file2]})
    ```

    Send a message as a reply to another message
    > Note: It's better to use `DiscordBot.reply()` to reply to messages, but if you want to use `DiscordBot.send()`, pass in a message_reference object to the options
    ```GDScript
    var embed = Embed.new().set_description("embeds can also be added")
    bot.send(message, "I replied to this message", {
        "embeds": [embed],
        "message_reference": {
            "message_id": message.id
        }
    })
    ```
  
* ### <a name="discordbot-edit"></a>edit(message: Message, content, options?: Dictionary) -> Message:
    Edits the message with same id as message.id

    #### @returns: Message, the new message

    | Type                     | Parameter | Description                                                                                                      |
    | ------------------------ | --------- | ---------------------------------------------------------------------------------------------------------------- |
    | Message                  | message   | The message to be edited                                                                                         |
    | String     \| Dictionary | content   | If a String is passed then it is the message content, if a Dictionary is passed then it is the message additions |
    | Dictionary               | options   | Optional message additions                                                                                       |

    > Note: The `content` and `options` are same as DiscordBot.send()
    
    > Note: Adding a file to a message that already has files results in both files existing on the new message.
    > To only have the new file remain, use Message.slice_attachments()

    #### Examples

    Edit the content of a message
    ```GDScript
    # Send a new message
    # Note: The yield is to ensure that the message is sent
    var msg = yield(bot.send(message, "This is the original content"), "completed")

    # Edit the sent message
    # Note: Here the msg is passed to bot.edit() and not message, since we want to edit msg
    var edited_msg = yield(bot.edit(msg, "This is the edited content"), "completed")
    ```

    Edit the embed of a message
    ```GDScript
    # Make an embed
    var embed = Embed.set_title("Test Title").set_description("Hello")

    # Send a message with embed
    var msg = yield(bot.send(message, {"embeds": [embed]}), "completed")

    # Update the embed
    embed.set_title("Edited Embed Title")

    # Edit the msg
    bot.edit(msg, {"embeds": [embed]})
    ```

* ### <a name="discordbot-reply"></a>reply(message: Message, content, options?: Dictionary) -> Message:
    Replies to a message

    #### @returns: Message, the new message

    > Note: The `content` and `options` are same as DiscordBot.send()

* ### <a name="discordbot-start-thread"></a>start_thread(message: Message, name: String, duration?: int) -> Dictionary:
    Creates a new thread with name as `name`, archive duration as `duration` and with the starter message as `message`

    #### @returns: Dictionary, the new thread channel

    #### Examples
    Start a new thread with the name as discord.gd
    ```GDScript
    bot.start_thread(message, "discord.gd")
    ```
    
* ### <a name="discordbot-get-guild-icon"></a>get_guild_icon(guild_id: String, size?: int) -> PoolByteArray:
    Gets the guild icon of the guild with id as `guild_id`

    #### @returns: PoolByteArray, the raw bytes of the guild icon image

    | Type | Parameter | Defaults | Description                                                                          |
    | ---- | --------- | -------- | ------------------------------------------------------------------------------------ |
    | int  | size      | 256      | The size of the guild icon image. One of 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 |

    > Note: To get the guild_icon as Image or ImageTexture use Helpers.to_png_image() and Helpers.to_image_texture()

    #### Examples
    Get the guild icon as an Image
    ```GDScript
    # The yield is to ensure that the guild icon is fetched
    var bytes = yield(bot.get_guild_icon("330264450148073474", {"size": 512}), "completed")

    var image = Helpers.to_png_image(bytes)
    ```

    Get the guild icon as an ImageTexture
    ```GDScript
    # The yield is to ensure that the guild icon is fetched
    var bytes = yield(bot.get_guild_icon("330264450148073474", {"size": 512}), "completed")

    var image = Helpers.to_png_image(bytes)
    var texture = Helpers.to_image_texture(image)
    ```
  
* ### <a name="discordbot-set-presence"></a>set_presence(options: Dictionary) -> void:
    Sets the presence of the bot

    ```GDScript
    options {
        status: String, status of the presence (See https://discord.com/developers/docs/topics/gateway#update-presence-status-types),
        afk: bool, whether or not the client is afk,

        activity: { (See https://discord.com/developers/docs/topics/gateway#activity-object)
            type: String, type of the presence,
            name: String, name of the presence,
            url: String, url of the presence,
            created_at: int, unix timestamp (in milliseconds) of when activity was added to user's session
        }
    }
    ```

    #### Examples
    
    Set the presence of the bot to "Playing Godot Engine"
    ```GDScript
    # After bot_ready signal has fired
    
    bot.set_presence({
        "status": "online",
        "afk": false,
        "activity": {
            "type": "game",
            "name": "Godot Engine",

        }
    })
    ```
