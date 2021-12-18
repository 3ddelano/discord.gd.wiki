<a name="__goto-top"></a>
**Version: 1.1.9**
> For documenation of previous versions [Click here](https://github.com/3ddelano/discord.gd/wiki/Documentation/_history)

> # Classes
* ### [DiscordBot](#class-discordbot)
* ### [Message](#class-message)
* ### [User](#class-user)
* ### [Embed](#class-embed)
* ### [Helpers](#class-helpers)
* ### [Bitfield](#class-bitfield)
* ### [MessageFlags](#class-messageflags)
* ### [DiscordInteraction](#class-discordinteraction)
* ### [MessageActionRow](#class-messageactionrow)
* ### [MessageButton](#class-messagebutton)
* ### [SelectMenu](#class-selectmenu)
* ### [ApplicationCommand](#class-applicationcommand)

> Note: Classes not explicitly mentioned are of type Dictionary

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
  | Type       | Name        | Defaults | Description                                                                           |
  | ---------- | ----------- | -------- | ------------------------------------------------------------------------------------- |
  | String     | TOKEN       | ""       | The token of the Discord Bot from Discord Developers                                  |
  | bool       | VERBOSE     | false    | If true, prints additional debug messages                                             |
  | int        | INTENTS     | 513      | [Gateway Intents](https://discord.com/developers/docs/topics/gateway#gateway-intents) |
  | User       | user        | null     | The bot's user account                                                                |
  | Dictionary | application | {}       | Partial bot's application                                                             |
  | Dictionary | guilds      | {}       | Guilds the bot is in mapped by their ids                                              |
  | Dictionary | channels    | {}       | Text channels and DM channels the bot can access mapped by their ids                  |
  

## Methods
  | Returns                     | Definition                                                                                                   |
  | --------------------------- | ------------------------------------------------------------------------------------------------------------ |
  | int                         | [add_member_role(guild_id: String, member_id: String, role_id: String)](#discordbot-add-member-role)         |
  | Dictionary                  | [create_dm_channel(recipient_id: String)](#discordbot-create-dm-channel)                                     |
  | int                         | [create_reaction(message, custom_emoji: String)](#discordbot-create-reaction)                                |
  | Variant                     | [delete(message: Message)](#discordbot-delete)                                                               |
  | int                         | [delete_reaction(message, custom_emoji: String, userid?: String)](#discordbot-delete-reaction)               |
  | int                         | [delete_reactions(message, custom_emoji: String)](#discordbot-delete-reactions)                              |
  | Message                     | [edit(message: Message, content, options?: Dictionary)](#discordbot-edit)                                    |
  | Array                       | [get_guild_emojis(guild_id: String)](#discordbot-get-guild-emojis)                                           |
  | PoolByteArray               | [get_guild_icon(guild_id: String, size?: int)](#discordbot-get-guild-icon)                                   |
  | Dictionary                  | [get_guild_member(guild_id: String, member_id: String)](#discordbot-get-guild-member)                        |
  | Array                       | [get_reactions(message, custom_emoji: String)](#discordbot-get-reactions)                                    |
  | void                        | [login()](#discordbot-login)                                                                                 |
  | Permissions                 | [permissions_for(user_id: String, channel_id: String)](#discordbot-permissions-for)                          |
  | Permissions                 | [permissions_in(channel_id: String)](#discordbot-permissions-in)                                             |
  | int                         | [remove_member_role(guild_id: String, member_id: String, role_id: String)](#discordbot-remove-member-role)   |
  | Message                     | [reply(message: Message, content, options?: Dictionary)](#discordbot-reply)                                  |
  | Message                     | [send(message_or_channelid: Variant, content, options?: Dictionary)](#discordbot-send)                       |
  | void                        | [set_presence(options: Dictionary)](#discordbot-set-presence)                                                |
  | Dictionary                  | [start_thread(message: Message, name: String, duration?: int)](#discordbot-start-thread)                     |
  | ApplicationCommand          | [register_command(command: ApplicationCommand, guild_id?: String)](#discordbot-register-command)             |
  | Array\<ApplicationCommand\> | [register_commands(commands: Array\<ApplicationCommand\>, guild_id?: String)](#discordbot-register-commands) |
  | int                         | [delete_command(command_id: String, guild_id?: String)](#discordbot-delete-command)                          |
  | int                         | [delete_commands(guild_id?: String)](#discordbot-delete-commands)                                            |
  | ApplicationCommand          | [get_command(command_id: String, guild_id?: String)](#discordbot-get-command)                                |
  | Array\<ApplicationCommand\> | [get_commands(guild_id?: String)](#discordbot-get-commands)                                                  |

## Signals
  See [Discord Gateway Intents](https://discord.com/developers/docs/topics/gateway#commands-and-events-gateway-events)
  * bot_ready(bot: DiscordBot)
	<br>Emitted when the bot is logged in to Discord.
	<br>**bot**: The Discord bot itself
  * message_create(bot: DiscordBot, message: Message, channel: Dictionary)
	<br>Emitted when the bot receives a new message.
	<br>**bot**: The Discord bot itself
	<br>**message**: The message that was received
	<br>**channel**: The channel in which the message was received
  * message_delete(bot: DiscordBot, message: Dictionary)
	<br>Emitted when any message was deleted.
	<br>**bot**: The Discord bot itself
	<br>**message**: The message that was deleted
  * message_reaction_add(bot: DiscordBot, data: Dictionary)
	<br>Emitted when a user reacts to a message.
	<br>**bot**: The Discord bot itself
	<br>**data**: Data emitted with the event (See [Event Fields](https://discord.com/developers/docs/topics/gateway#message-reaction-add-message-reaction-add-event-fields))
  * message_reaction_remove(bot: DiscordBot, data: Dictionary)
	<br>Emitted when a user removes a reaction from a message.
	<br>**bot**: The Discord bot itself
	<br>**data**: Data emitted with the event (See [Event Fields](https://discord.com/developers/docs/topics/gateway#message-reaction-remove-message-reaction-remove-event-fields))
  * message_reaction_remove_all(bot: DiscordBot, data: Dictionary)
	<br>Emitted when a explicitly removes all reactions from a message.
	<br>**bot**: The Discord bot itself
	<br>**data**: Data emitted with the event (See [Event Fields](https://discord.com/developers/docs/topics/gateway#message-reaction-remove-all-message-reaction-remove-all-event-fields))
  * message_reaction_remove_emoji(bot: DiscordBot, data: Dictionary)
	<br>Emitted when a bot removes all instances of a given emoji from the reactions of a message.
	<br>**bot**: The Discord bot itself
	<br>**data**: Data emitted with the event (See [Event Fields](https://discord.com/developers/docs/topics/gateway#message-reaction-remove-emoji-message-reaction-remove-emoji))
  * guild_create(bot: DiscordBot, guild: Dictionary)
	<br>Emitted when the bot joins a new guild
	<br>**bot**: The Discord bot itself
	<br>**guild**: The guild that was just joined
  * guild_delete(bot: DiscordBot, guild_id: String)
	<br>Emitted when the bot leaves a guild
	<br>**bot**: The Discord bot itself
	<br>**guild_id**: The id of the guild that was left
  * interaction_create(bot: DiscordBot, interaction: DiscordInteraction)
	<br>Emitted when a new interaction is created
	<br>**bot**: The Discord bot itself
	<br>**interaction**: The interaction which was created

## Method Descriptions
* ### <a name="discordbot-login"></a>login() -> void
	Connects the bot to the Discord websocket gateway.
	> Note: If you want to set `DiscordBot.INTENTS` to a custom value, set it before calling `DiscordBot.login()`

	> Note: The bot's `DiscordBot.TOKEN` must be set prior to calling `DiscordBot.login()`
	

* ### <a name="discordbot-send"></a>send(message_or_channelid: Variant, content, options?: Dictionary) -> Message:
	Sends a message to a channel
	
 | Type                     | Parameter            | Description                                                                                                      |
 | ------------------------ | -------------------- | ---------------------------------------------------------------------------------------------------------------- |
 | Variant                  | message_or_channelid | Either the channelid or the message from which to extract the channel_id                                         |
 | String     \| Dictionary | content              | If a String is passed then it is the message content, if a Dictionary is passed then it is the message additions |
 | Dictionary               | options              | Optional message additions                                                                                       |

	options: Dictionary
	```GDScript
	{
		embeds?: Array of Embed,
		files?: Array of Dictionary(File)
		tts?: bool,
		allowed_mentions?: Dictionary (https://discord.com/developers/docs/resources/channel#allowed-mentions-object)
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
		bot.send(message, "hello")
		# or
		# bot.send("453816730284851201", "hello")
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
	
	bot.send(message, "hello", {"embeds": [embed]})
	```

	Send only a image file
	```GDScript
	# Read the image file
	var file = File.new()
	file.open("res://icon.png", File.READ)
	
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

* ### <a name="discordbot-delete"></a>delete(message: Message) -> Variant:
	Deletes the message with same id as message.

	The function returns `true` if the message is deleted, otherwise it returns a `Dictionary` having keys: code and error.

	> Note: The bot should have `MANAGE_MESSAGES` permission inorder to delete messages of other users.
	
	#### Examples
	Delete a message sent by the bot
	```GDScript
	# Send a new message
	# Note: The yield is to ensure that the message is sent
	var msg = yield(bot.send(message, "This message will be delete"), "completed")

	# Delete the sent message
	var res = yield(bot.delete(msg), "completed")
	```

	Delete a message sent by a user
	```GDScript
	# Delete the message
	var res = yield(bot.delete(message), "completed")
	```

* ### <a name="discordbot-reply"></a>reply(message: Message, content, options?: Dictionary) -> Message:
	Replies to a message

	> Note: The `content` and `options` are same as DiscordBot.send()

* ### <a name="discordbot-start-thread"></a>start_thread(message: Message, name: String, duration?: int) -> Dictionary:
	Creates a new thread with name as `name`, archive duration as `duration` and with the starter message as `message`.
	It returns the information of the new thread.

	#### Examples
	Start a new thread with the name as discord.gd
	```GDScript
	bot.start_thread(message, "discord.gd")
	```
	
* ### <a name="discordbot-get-guild-icon"></a>get_guild_icon(guild_id: String, size?: int) -> PoolByteArray:
	Returns the guild icon of the guild with id as `guild_id`
	It returns the raw bytes of the guild icon image.

 | Type | Parameter | Defaults | Description                                                                          |
 | ---- | --------- | -------- | ------------------------------------------------------------------------------------ |
 | int  | size      | 256      | The size of the guild icon image. One of 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 |

	> Note: To get the guild_icon as an Image or ImageTexture use Helpers.to_png_image() and Helpers.to_image_texture()

	#### Examples
	Get the guild icon as an Image
	```GDScript
	# The yield is to ensure that the guild icon is fetched
	var bytes = yield(bot.get_guild_icon("330264450148073474", 512), "completed")

	var image = Helpers.to_png_image(bytes)
	```

	Get the guild icon as an ImageTexture
	```GDScript
	# The yield is to ensure that the guild icon is fetched
	var bytes = yield(bot.get_guild_icon("330264450148073474", 512), "completed")

	var image = Helpers.to_png_image(bytes)
	var texture = Helpers.to_image_texture(image)
	```
  
* ### <a name="discordbot-set-presence"></a>set_presence(options: Dictionary) -> void:
	Sets the presence of the bot

	```GDScript
	options {
		status: String, status of the presence (https://discord.com/developers/docs/topics/gateway#update-presence-status-types),
		afk: bool, whether or not the client is afk,

		activity: { (https://discord.com/developers/docs/topics/gateway#activity-object)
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
* ### <a name="discordbot-permissions-in"></a>permissions_in(channel_id: String) -> Permissions:
	Returns the permissions the bot has in a specific channel after applying channel overwrites

	#### Examples
	Check if the bot has the SEND_MESSAGES pemissions before sending a message
	```GDScript
	var perms = bot.permissions_in(message.channel_id)
	if not perms.has("SEND_MESSAGES"):
		return
	
	bot.send(message, "I can send messages :)")
	```

* ### <a name="discordbot-permissions-for"></a>permissions_for(user_id: String, channel_id: String) -> Permissions:
	Returns the permissions for a specific user in a specific channel after applying channel overwrites

	> Note: This currently only works for the Bot, since loading the guild users requires the GUILD_MEMBERS priviledged intent.

* ### <a name="discordbot-get-guild-member"></a>get_guild_member(guild_id: String, member_id: String) -> Dictionary:
	Fetches a specific guild member data

	#### Examples
	Get the guild member data of the user who sent the message
	```GDScript
	var member_id = message.author.id
	var member = yield(bot.get_guild_member(message.guild_id, member_id), "completed")
	print(member)
	```

* ### <a name="discordbot-add-member-role"></a>add_member_role(guild_id: String, member_id: String, role_id: String) -> int:
	Adds the role to the member

	> Note: This requires the `MANAGE_ROLES` permission

	> Note: It returns the HTTP response code (204 is success)
	
	#### Examples
	Add the role with id `374446838406709259` to the user who sent the message
	```GDScript
	var member_id = message.author.id
	var res = yield(bot.add_member_role(message.guild_id, member_id, "374446838406709259"), "completed")
	print(res) # Prints the HTTP response code (204 is success)
	```

* ### <a name="discordbot-remove-member-role"></a>remove_member_role(guild_id: String, member_id: String, role_id: String) -> int:
	Removes the role from the member
	> Note: This requires the `MANAGE_ROLES` permission

	> Note: It returns the HTTP response code (204 is success)

	#### Examples
	Remove the role with id `374446838406709259` from the user who sent the message
	```GDScript
	var member_id = message.author.id
	var res = yield(bot.remove_member_role(message.guild_id, member_id, "374446838406709259"), "completed")
	print(res) # Prints the HTTP response code (204 is success)
	```

* ### <a name="discordbot-get-guild-emojis"></a>get_guild_emojis(guild_id: String) -> Array:
	Returns an array of all the custom emojis of the guild

	#### Examples
	Get the custom emojis of the guild in which the message was sent
	```GDScript
	var emojis = yield(bot.get_guild_emojis(message.guild_id), "completed")
	print(emojis)
	```

* ### <a name="discordbot-create-dm-channel"></a>create_dm_channel(recipient_id: String) -> Dictionary:
	Returns the channel object of the DM channel between the bot and the recipient

	#### Examples
	Send the user with id "32123387577696256" a DM
	```GDScript
	var dm_channel = yield(bot.create_dm_channel("321233875776962560"), "completed")
	bot.send(dm_channel.id, "Hey this is a dm")
	```

* ### <a name="discordbot-create-reaction"></a>create_reaction(message, custom_emoji: String) -> int:
	Creates a reaction for the message. Returns the http response code (204 is success).

	> Note: ONLY CUSTOM EMOJIS ARE SUPPORTED since Godot can't handle unicode emojis. Pass only the Id of the custom emoji to `custom_emoji`.

	> Note: This requires the `READ_MESSAGE_HISTORY` permission. Additionally, if nobody else has reacted to the message using this emoji, this endpoint requires the `ADD_REACTIONS` permission to be present on the current user

	#### Examples
	React with an animated parrot
	```GDScript
	bot.create_reaction(message, "565171769187500032")
	```

	React with an animated parrot and a white checkmark in order
	```GDScript
	yield(bot.create_reaction(message, "completed") # animated parrot
	yield(bot.create_reaction(message, "556051807504433152"), "completed") # white checkmark
	```

	React without using the entire Message object
	```GDScript
	yield(bot.create_reaction({"id": message.id, "channel_id": message.channel_id}, "565171769187500032"), "completed")
	```

* ### <a name="discordbot-delete-reaction"></a>delete_reaction(message, custom_emoji: String, userid?: String) -> int:
	Deletes the reaction of an emoji of the bot or a specific user for the message. Returns the http response code (204 is success).

	> Note: ONLY CUSTOM EMOJIS ARE SUPPORTED since Godot can't handle unicode emojis. Pass only the Id of the custom emoji to `custom_emoji`.

	> Note: This requires the `MANAGE_MESSAGES` permission

	userid: The user id of the user to delete the reaction from. If not provided, the bot's reaction will be removed.

	#### Examples
	Delete the bot's reaction of an animated parrot
	```GDScript
	# First react to the message
	yield(bot.create_reaction(message, "565171769187500032"), "completed")
	
	# Then delete that reaction
	yield(bot.delete_reaction(message, "565171769187500032"), "completed")
	```

	Delete the bot's reaction of an animated parrot and a white checkmark in order
	```GDScript
	# First react to the message
	yield(bot.create_reaction(message, "565171769187500032"), "completed") # animated parrot
	yield(bot.create_reaction(message, "556051807504433152"), "completed") # white checkmark

	# Then delete those reactions
	yield(bot.delete_reaction(message, "565171769187500032"), "completed")
	yield(bot.delete_reaction(message, "556051807504433152"), "completed")
	```

	Delete the reaction of the user
	```GDScript
	# First react to the message with an animated parrot
	yield(bot.create_reaction(message, "565171769187500032"), "completed")

	# Wait for some time so the user can also react with the same emoji
	yield(get_tree().create_timer(2), "timeout")

	# Then delete the user's reaction
	yield(bot.delete_reaction(message, "565171769187500032", message.author.id), "completed")
	```

	Delete the reaction of the user as soon as it was reacted to
	```GDScript
	# This method is connected to the DiscordBot.message_reaction_add signal
	func _on_DiscordBot_message_reaction_add(bot: DiscordBot, data: Dictionary):
		# Make sure the emoji was a CUSTOM EMOJI
		if !data.emoji.id:
			return

		# Make sure it's not the bot's reaction
		if data.member.user.id == bot.user.id:
			return

		# Delete the user's reaction to the CUSTOM EMOJI
		bot.delete_reaction(data, data.emoji.id, data.member.user.id)
	```

* ### <a name="discordbot-delete-reactions"></a>delete_reactions(message, custom_emoji: String) -> int:
	Deletes all reactions of the emoji on the message. Returns the http response code (204 is success).

	> Note: ONLY CUSTOM EMOJIS ARE SUPPORTED since Godot can't handle unicode emojis. Pass only the Id of the custom emoji to `custom_emoji`.

	> Note: This requires the `MANAGE_MESSAGES` permission

	#### Examples
	Delete all reactions on the animated parrot emoji the mesasge
	```GDScript
	# First react to the message with the animated parrot
	yield(bot.create_reaction(message, "565171769187500032"), "completed")

	# Wait for some time so the user can also react with the same emoji
	yield(get_tree().create_timer(2), "timeout")

	# Then delete the two reactions on the animated parrot emoji: the bot's and the user's
	yield(bot.delete_reactions(message, "565171769187500032"), "completed")
	```

* ### <a name="discordbot-get-reactions"></a>get_reactions(message, custom_emoji: String) -> Array:
	Returns a list of users that reacted with this emoji.

	> Note: ONLY CUSTOM EMOJIS ARE SUPPORTED since Godot can't handle unicode emojis. Pass only the Id of the custom emoji to `custom_emoji`.

	#### Examples
	Get the list of users who reacted to the animated parrot emoji
	```GDScript
	var reacted_users = yield(bot.get_reactions(message, '565171769187500032'), 'completed')
	print(reacted_users)
	
	# Note this returns the user as a Dictionary, if you want is as a User object use the following:
	for userdata in reacted_users:
		var user: User = User.new(bot, userdata)
		print(user)
	```

* ### <a name="discordbot-register-command"></a>register_command(command: ApplicationCommand, guild_id?: String) -> ApplicationCommand:
	Register the command as a global or guild level command.

	> Note: While developing commands it's better to use guild level commands since they update instantly while global commands take upto 1hr to update.

	##### See [Discord registering a command docs](https://discord.com/developers/docs/interactions/application-commands#registering-a-command)

	#### Examples
	Register a global command
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("ping").set_description("Check my latency")
	bot.register_command(cmd1)
	```

	Register command for a guild
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("ping").set_description("Check my latency")
	
	# Register the command for the guild with id "330264450148073474"
	bot.register_command(cmd1, "330264450148073474")
	```

	Register a global command with options (Specific example)
	```GDScript
	# This results in a single command "market" which can be scoped to multiple resources
	# "fruits" or "vegetables" which can be scoped to multiple actions "buy" or "sell".
	# The action to buy a vegetable can further be scoped to a fixed set of
	# values "carrot", "cabbage" or "potato" 
	var cmd1 = ApplicationCommand.new().set_name("market").set_description("Buy or sell items from the market")

	# Add a sub command group "fruits" to the command, which has two sub commands "buy" and "sell"
	cmd1.add_option(ApplicationCommand.sub_command_group_option('fruits', 'Buy or sell some fruits', {
		"options": [
			ApplicationCommand.sub_command_option("buy", "Buy a fruit"),
			ApplicationCommand.sub_command_option("sell", "Sell a fruit"),
		]
	}))

	# Add a sub command group "vegetables" to the command, which has two sub commands "buy" and "sell"
	# The sell sub command is limited to "carrot", "cabbage" and "potato"
	cmd1.add_option(ApplicationCommand.sub_command_group_option('vegetables', 'Buy or sell some vegetables', {
		"options": [
			ApplicationCommand.sub_command_option("buy", "Buy a vegetable", {
				"options": [
					ApplicationCommand.string_option("vegetable", "The vegetable to buy", {
						"required": true,
						"choices": [
							ApplicationCommand.choice("Buy a carrot", "carrot"),
							ApplicationCommand.choice("Buy a cabbage", "cabbage"),
							ApplicationCommand.choice("Buy a potato", "potato"),
						]
					})
				]
			}),
			ApplicationCommand.sub_command_option("sell", "Sell a vegetable"),
		]
	}))
	bot.register_command(cmd1)
	```

* ### <a name="discordbot-register-commands"></a>register_commands(commands: Array\<ApplicationCommand\>, guild_id?: String) -> Array\<ApplicationCommand\>:
	Bulk register multiple commands as a global or guild level commands.

	> Note: This will overwrite all types of application commands: slash commands, user commands, and message commands.

	#### Examples
	Register two global commands
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("ping").set_description("Check my latency")
	var cmd2 = ApplicationCommand.new().set_name("help").set_description("Shows some helpful information")
	var cmd3 = ApplicationCommand.new().set_name("joke").set_description("Tells a joke")
	bot.register_commands([cmd1, cmd2, cmd3])
	```

	Register three commands for a guild
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("ping").set_description("Check my latency")
	var cmd2 = ApplicationCommand.new().set_name("help").set_description("Shows some helpful information")
	var cmd3 = ApplicationCommand.new().set_name("joke").set_description("Tells a joke")
	
	# Register the command for the guild with id "330264450148073474"
	bot.register_commands([cmd1, cmd2, cmd3], "330264450148073474")
	```


* ### <a name="discordbot-delete-command"></a>delete_command(command_id: String, guild_id?: String) -> int:
	Delete a global or guild level command. Returns the HTTP response code (204 is success).

	#### Examples
	Delete a global command
	```GDScript
	# Delete command with id "123456789"
	bot.delete_command("123456789")
	```


* ### <a name="discordbot-delete-commands"></a>delete_commands(guild_id?: String) -> int:
	Deletes all global or guild level commands. Returns the HTTP response code (204 is success).

	#### Examples
	Delete all global commands
	```GDScript
	bot.delete_commands()
	```

	Delete all commands for a guild
	```GDScript
	# Delete all commands for the guild with id "330264450148073474"
	bot.delete_commands("330264450148073474")
	```

* ### <a name="discordbot-get-command"></a>get_command(command_id: String, guild_id?: String) -> ApplicationCommand:
	Fetch a global or guild level command.

* ### <a name="discordbot-get-commands"></a>get_commands(guild_id?: String) -> Array\<ApplicationCommand\>:
	Fetch all global or guild level commands.

<br>
<br>
<br>
<br>

> # Class: Message
##### Inherits: None
```
Represents a message from, or to Discord.
```

## Description
  Stores all the data related to a message from Discord. It also has a few methods to manage the data in the message. 

> Note: To print a Message, use Message.print() instead of print(Message)

## Properties (See [Discord Message Structure](https://discord.com/developers/docs/resources/channel#message-object-message-structure))
| Type       | Name               | Defaults | Description                                                                                                                                                                                     |
| ---------- | ------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| String     | id                 | ""       | The id of the message                                                                                                                                                                           |
| String     | channel_id         | ""       | The id of the channel from which the message originated                                                                                                                                         |
| String     | guild_id           | ""       | The id of the guild from which the message originated                                                                                                                                           |
| User       | author             | {}       | The User from which the message originated                                                                                                                                                      |
| Dictionary | member             | {}       | The partial guild member from which the message originated                                                                                                                                      |
| String     | content            | ""       | The text content of the message                                                                                                                                                                 |
| String     | timestamp          | ""       | ISO8601 timestamp when the message was sent                                                                                                                                                     |
| String     | edited_timestamp   | ""       | ISO8601 timestamp when the message was edited (or null if never)                                                                                                                                |
| bool       | tts                | false    | Whether or not the message is text to speech                                                                                                                                                    |
| bool       | mention_everyone   | false    | Whether or not the message mentions everyone                                                                                                                                                    |
| Array      | mentions           | []       | An Array of user objects, with an additional partial member field                                                                                                                               |
| Array      | mention_roles      | []       | An Array of roles mentioned in the message (See [Discord Role Structure](https://discord.com/developers/docs/topics/permissions#role-object-role-structure))                                    |
| Array      | mention_channels   | []       | An Array of channels mentioned in the message (See [Discord Channel Mention Structure](https://discord.com/developers/docs/resources/channel#channel-mention-object-channel-mention-structure)) |
| Array      | attachments        | []       | An Array of attachments in the message                                                                                                                                                          |
| Array      | embeds             | []       | An Array of embeds in the message                                                                                                                                                               |
| Array      | reactions          | []       | An Array of reactions of the message (See [Discord Reaction Structure](https://discord.com/developers/docs/resources/channel#reaction-object-reaction-structure))                               |
| bool       | pinned             | false    | Whether or not the message is pinned                                                                                                                                                            |
| String     | type               | ""       | The type of the message                                                                                                                                                                         |
| Dictionary | message_reference  | {}       | Data showing the source of a crosspost, channel follow add, pin or message reply                                                                                                                |
| Dictionary | referenced_message | {}       | The message associated with the message_reference                                                                                                                                               |

## Methods
  | Returns | Definition                                                                                                   |
  | ------- | ------------------------------------------------------------------------------------------------------------ |
  | void    | [print()](#message-print)                                                                                    |
  | void    | [slice_attachments(index: int, delete_count?: int, replace_attachments?: Array)](#message-slice-attachments) |

## Method Descriptions
* ### <a name="message-print"></a>print() -> void
	Prints the Message
	> Note: Use this instead of `print(Message)`

* ### <a name="message-slice-attachments"></a>slice_attachments(index: int, delete_count?: int, replace_attachments?: Array) -> void
	Removes, replaces, and inserts attachments in the Message.
	
	> Note: The maximum file size of the Message must be less than 8MB

 | Type  | Parameter           | Defaults | Description                                                                |
 | ----- | ------------------- | -------- | -------------------------------------------------------------------------- |
 | int   | index               | Required | The index of the first attachment in the Message.attachments to be removed |
 | int   | delete_count        | 1        | The number of attachments to remove                                        |
 | Array | replace_attachments | []       | The replacing attachments, an array of Dictionary(Attachment)              |

	Dictionary(Attachment): Dictionary (See [Discord Message Attachment Structure](https://discord.com/developers/docs/resources/channel#attachment-object-attachment-structure))
	```GDScript
	{
		id: String, the id of the attachment,
		filename: String, the name of the file attached,
		content_type: String, MIME type of the file,
		size: int, size of the file in bytes,
		url: String, source url of the file
		proxy_url: String, a proxied url of the file,
		height?: int, height of file (if image),
		width?: int, width of file (if image)
		
	}
	```
<br>
<br>
<br>
<br>

> # Class: User
##### Inherits: None
```
Represents a user on Discord.
```

## Description
  Stores all the data related to a user from Discord. It also has a few methods to manage the user data. 

## Properties (See [Discord User Structure](https://discord.com/developers/docs/resources/user#user-object-user-structure))
| Type   | Name          | Description                                                                                                                                         |
| ------ | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| String | id            | The id of the user                                                                                                                                  |
| String | username      | The username of the user                                                                                                                            |
| String | discriminator | The discriminator of the user                                                                                                                       |
| String | avatar        | The avatar hash of the user                                                                                                                         |
| bool   | bot           | Whether or not the user is a bot                                                                                                                    |
| bool   | system        | Wheter or not the user is an Official Discord System user                                                                                           |
| bool   | mfa_enabled   | Whether or not the user has two factor enabled on their account                                                                                     |
| String | locale        | The chosen language of the user                                                                                                                     |
| bool   | verified      | Whether or not user's email is verified                                                                                                             |
| String | email         | The email of the user                                                                                                                               |
| int    | flags         | The flags of the user (See [Discord User Flags](https://discord.com/developers/docs/resources/user#user-object-user-flags))                         |
| int    | premium_type  | The type of Nitro subscription of the user (See [Discord Premium Types](https://discord.com/developers/docs/resources/user#user-object-user-flags)) |
| int    | public_flags  | The public flags of the user (See [Discord User Flags](https://discord.com/developers/docs/resources/user#user-object-user-flags)                   |

## Methods
  | Returns       | Definition                                                                   |
  | ------------- | ---------------------------------------------------------------------------- |
  | PoolByteArray | [get_default_avatar()](#user-get-default-avatar)                             |
  | String        | [get_default_avatar_url()](#user-get-default-avatar-url)                     |
  | PoolByteArray | [get_display_avatar(options?: Dictionary)](#user-get-display-avatar)         |
  | String        | [get_display_avatar_url(options?: Dictionary)](#user-get-display-avatar-url) |

## Method Descriptions
* ### <a name="user-get-display-avatar-url"></a>get_display_avatar_url(options?: Dictionary) -> String
	Returns the url of the user's avatar icon
	> Note: If the user has no avatar set, the default avatar url will be returned

	options: Dictionary 
	```GDScript
	{
		format: String, one of "webp", "png", "jpg", "jpeg", "gif" (default "png"),
		size: int, one of 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 (default 256),
		dynamic: bool, if true the format will automatically change to gif 
					   for animated avatars (default false)
	}
	```

	#### Examples
	Use the user's avatar image in an embed
	```GDScript
	var avatar_url = message.author.get_display_avatar_url()
	var embed = Embed.new().set_image(avatar_url)
	bot.send(message, {"embeds": [embed]})
	```

* ### <a name="user-get-default-avatar-url"></a>get_default_avatar_url() -> String
	Returns the url of the user's default avatar icon
	
* ### <a name="user-get-display-avatar"></a>get_display_avatar(options?: Dictionary) -> PoolByteArray
	Returns the raw bytes of the user's avatar icon
	> Note: To get the avatar as an Image or ImageTexture use Helpers.to_png_image() and Helpers.to_image_texture()

	> Note: If the user has no avatar set, the default avatar will be returned

	options: Dictionary 
	```GDScript
	{
		format: String, one of "webp", "png", "jpg", "jpeg", "gif" (default "png"),
		size: int, one of 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 (default 256),
		dynamic: bool, if true the format will automatically change to gif 
					   for animated avatars (default false)
	}
	```

	#### Examples
	Get the user's avatar as a PNG ImageTexture
	```GDScript
	# Note: The yield is to ensure that the avatar is received
	var bytes = yield(user.get_display_avatar(), "completed")

	# Convert the bytes to an Image
	var image = Helpers.to_png_image(bytes)

	# Convert the Image to ImageTexture
	var texture = Helpers.to_image_texture(image)
	```

	Gets the user's avatar as a GIF automatically
	```GDScript
	# Gets the GIF bytes if the user has an animated avatar
	var bytes = yield(user.get_display_avatar({
		"dynamic": true
	}), "completed")

	# Reply with the user's avatar as a GIF
	bot.reply(message, {
		"content": "Your avatar is "
		"files": [
			{
				"name": "avatar.gif",
				"media_type":  "image/gif",
				"data": bytes
			}
		]
	})
	```

* ### <a name="user-get-default-avatar"></a>get_default_avatar() -> PoolByteArray
	Returns the raw bytes of the user's default avatar icon
	> Note: To get the avatar as an Image or ImageTexture use Helpers.to_png_image() and Helpers.to_image_texture()

<br>
<br>
<br>
<br>

> # Class: Embed
##### Inherits: None
```
Wrapper for an Embed on Discord
```
## Description
  Contains all the data of an embed. It also has a few chainable methods to make creating embeds easy

## Properties (See [Discord Embed Stucture](https://discord.com/developers/docs/resources/channel#embed-object-embed-structure))
| Type       | Name        | Defaults | Description                                                                                                                       |
| ---------- | ----------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| String     | title       | ""       | The title of the Embed                                                                                                            |
| String     | type        | "rich"   | The type of the Embed (See [Discord Embed Types](https://discord.com/developers/docs/resources/channel#embed-object-embed-types)) |
| String     | description | ""       | The description of the Embed                                                                                                      |
| String     | url         | ""       | The url of the Embed                                                                                                              |
| String     | timestamp   | ""       | The ISO8601 timestamp of the Embed (or null)                                                                                      |
| int        | color       | ""       | The color code of the Embed                                                                                                       |
| Dictionary | footer      | {}       | Footer information                                                                                                                |
| Dictionary | image       | {}       | Image information                                                                                                                 |
| Dictionary | thumbnail   | {}       | Thumbnail information                                                                                                             |
| Dictionary | video       | {}       | Video information                                                                                                                 |
| Dictionary | provider    | {}       | Provider information                                                                                                              |
| Dictionary | author      | {}       | Author information                                                                                                                |
| Dictionary | fields      | {}       | Fields information                                                                                                                |

footer: Dictionary (See [Discord Embed Footer Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-footer-structure))
```GDScript
{
	text: String, text of the footer,
	icon_url?: String, url of footer icon,
	proxy_url?: String, proxied url of footer icon
}
```

image: Dictionary (See [Discord Embed Image Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-image-structure))
```GDScript
{
	url?: String, source url of image,
	proxy_url?: String, proxied url of image,
	height?: int, height of image,
	width?: int, width of image
}
```

thumbnail: Dictionary (See [Discord Embed Thumbnail Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-thumbnail-structure))
```GDScript
{
	url?: String, source url of thumbnail,
	proxy_url?: String, proxied url of thumbnail,
	height?: int, height of thumbnail,
	width?: int, width of thumbnail
}
```

video: Dictionary (See [Discord Embed Video Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-video-structure))
```GDScript
{
	url?: String, source url of video,
	proxy_url?: String, proxied url of video,
	height?: int, height of video,
	width?: int, width of video
}
```

provider: Dictionary (See [Discord Embed Provider Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-provider-structure))
```GDScript
{
	name?: String, name of provider
	url?: String, url of provider,
}
```

author: Dictionary (See [Discord Embed Author Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-author-structure))
```GDScript
{
	name?: String, name of author,
	url?: String, url of author,
	icon_url?: String, url of author icon,
	proxy_url?: String, proxied url of author icon
}
```

field: Dictionary (See [Discord Embed Field Structure](https://discord.com/developers/docs/resources/channel#embed-object-embed-field-structure))
```GDScript
{
	name: String, name of the field,
	value: String, value of the field,
	inline?: bool, whether or not this field should display inline
}
```

## Methods
  | Returns | Definition                                                                                              |
  | ------- | ------------------------------------------------------------------------------------------------------- |
  | Embed   | [add_field(name: String, value: String, inline?: bool)](#embed-add-field)                               |
  | void    | [print()](#embed-print)                                                                                 |
  | Embed   | [set_author(name: String, url?: String, icon_url?: String, proxy_icon_url?: String)](#embed-set-author) |
  | Embed   | [set_color(color: Variant)](#embed-set-color)                                                           |
  | Embed   | [set_description(description: String)](#embed-set-description)                                          |
  | Embed   | [set_footer(text: String, icon_url?: String, proxy_icon_url?: String)](#embed-set-footer)               |
  | Embed   | [set_image(url: String, width?: int, height?: int, proxy_url?: String)](#embed-set-image)               |
  | Embed   | [set_provider(name: String, url?: String)](#embed-set-provider)                                         |
  | Embed   | [set_thumbnail(url: String, width?: int, height?: int, proxy_url?: String)](#embed-set-thumbnail)       |
  | Embed   | [set_timestamp(timestamp: String)](#embed-set-timestamp)                                                |
  | Embed   | [set_title(title: String)](#embed-set-title)                                                            |
  | Embed   | [set_type(type: String)](#embed-set-type)                                                               |
  | Embed   | [set_url(url: String)](#embed-set-url)                                                                  |
  | Embed   | [set_video(url: String, width?: int, height?: int, proxy_url?: String)](#embed-set-video)               |
  | Embed   | [slice_fields(index: int, delete_count?: int, replace_fields?: Array)](#embed-slice-fields)             |

  > Note: Getters are also defined for the above function which all return Dictionary

  > Note: All set methods and add_fields return the Embed itself, so chaining of methods is possible

## Method Descriptions
* ### <a name="embed-set-title"></a>set_title(title: String) -> Embed
	Sets the title of the Embed

* ### <a name="embed-set-type"></a>set_type(type: String) -> Embed
	Sets the type of the Embed

* ### <a name="embed-set-description"></a>set_description(description: String) -> Embed
	Sets the description of the Embed

* ### <a name="embed-set-url"></a>set_url(url: String) -> Embed
	Sets the url of the Embed

* ### <a name="embed-set-timestamp"></a>set_timestamp(timestamp: String) -> Embed
	Sets the timestamp of the Embed
	
	#### Examples
	Set the timestamp of an embed to the current ISO8601 timestamp
	
	```GDScript
	var embed = Embed.new().set_timestamp()
	```

* ### <a name="embed-set-color"></a>set_color(color: Variant) -> Embed
	Sets the color of the Embed

	color: Array, Supports RGB color,
		   String, supports HEX color,
		   int, supports decimal integer
	
	#### Examples
	An rgb color
	```GDScript
	var embed = Embed().new().set_color([255, 0, 255])
	```

	A hex color
	```GDScript
	var embed = Embed().new().set_color("#ff55ff")
	```

	A decimal color
	```GDScript
	var embed = Embed().new().set_color(16711935)
	```

* ### <a name="embed-set-footer"></a>set_footer(text: String, icon_url?: String, proxy_icon_url?: String) -> Embed
	Sets the footer of the Embed

 | Type   | Parameter      | Description                    |
 | ------ | -------------- | ------------------------------ |
 | String | text           | The text of the footer         |
 | String | icon_url       | The url of footer icon         |
 | String | proxy_icon_url | The proxied url of footer icon |

* ### <a name="embed-set-image"></a>set_image(url: String, width?: int, height?: int, proxy_url?: String) -> Embed
	Sets the image of the Embed

 | Type   | Parameter | Description                    |
 | ------ | --------- | ------------------------------ |
 | String | url       | The url of embed image         |
 | int    | width     | The width of embed image       |
 | int    | height    | The height url of embed image  |
 | String | proxy_url | The proxied url of embed image |

* ### <a name="embed-set-thumbnail"></a>set_thumbnail(url: String, width?: int, height?: int, proxy_url?: String) -> Embed
	Sets the thumbnail of the Embed

 | Type   | Parameter | Description                        |
 | ------ | --------- | ---------------------------------- |
 | String | url       | The url of embed thumbnail         |
 | int    | width     | The width of embed thumbnail       |
 | int    | height    | The height url of embed thumbnail  |
 | String | proxy_url | The proxied url of embed thumbnail |

* ### <a name="embed-set-video"></a>set_video(url: String, width?: int, height?: int, proxy_url?: String) -> Embed
	Sets the video of the Embed

 | Type   | Parameter | Description                    |
 | ------ | --------- | ------------------------------ |
 | String | url       | The url of embed video         |
 | int    | width     | The width of embed video       |
 | int    | height    | The height url of embed video  |
 | String | proxy_url | The proxied url of embed video |

* ### <a name="embed-set-provider"></a>set_provider(name: String, url?: String) -> Embed
	Sets the provider of the Embed

 | Type   | Parameter | Description                |
 | ------ | --------- | -------------------------- |
 | String | name      | The name of embed provider |
 | String | url       | The url of embed provider  |

* ### <a name="embed-set-author"></a>set_author(name: String, url?: String, icon_url?: String, proxy_icon_url?: String) -> Embed
	Sets the author of the Embed

 | Type   | Parameter      | Description                    |
 | ------ | -------------- | ------------------------------ |
 | String | name           | The name of embed author       |
 | String | url            | The url of embed author        |
 | String | icon_url       | The url of author icon         |
 | String | proxy_icon_url | The proxied url of author icon |

	#### Examples
	Set the author of an Embed
	```GDScript
	var embed = Embed.new().set_author("Delano Lourenco", "https://url_to_image_file.png")
	```

* ### <a name="embed-add-field"></a>add_field(name: String, value: String, inline?: bool) -> Embed
	Sets the field of the Embed

	> Note: An Embed can have a max of 25 fields

 | Type   | Parameter | Description                                     |
 | ------ | --------- | ----------------------------------------------- |
 | String | name      | The name of the embed field                     |
 | String | value     | The value of the  embed field                   |
 | bool   | inline    | Whether or not this field should display inline |

	#### Examples
	Add multiple fields to an Embed
	```GDScript
	# Make the embed
	var embed = Embed.new()
	embed.add_field("field 1", "text 1")
	embed.add_field("field 2", "text 2")
	embed.add_field("field 3", "inline text 1", true)
	embed.add_field("field 4", "inline text 1", true)

	# Send the embed
	bot.send(message, {"embeds": [embed]})
	```

* ### <a name="embed-slice-fields"></a>slice_fields(index: int, delete_count?: int, replace_fields?: Array) -> Embed
	Removes, replaces, and inserts fields in the Embed.
	
 | Type  | Parameter      | Defaults | Description                                                     |
 | ----- | -------------- | -------- | --------------------------------------------------------------- |
 | int   | index          | Required | The index of the first field in the Embeds.fields to be removed |
 | int   | delete_count   | 1        | The number of fields to remove                                  |
 | Array | replace_fields | []       | The replacing fields, an array of Dictionary(field)             |

	Dictionary(field): Dictionary
	```GDScript
	{
		name: String, name of the field,
		value: String, value of the field,
		inline?: bool, whether or not this field should display inline
	}
	```

* ### <a name="embed-print"></a>print() -> void
	Prints the Embed

	> Note: To print an Embed, use Embed.print() instead of print(Embed)

<br>
<br>
<br>
<br>

> # Class: Helpers
##### Inherits: None
```
General purpose functions
```
## Description
  General purpose functions which Discord.gd makes use of.

## Static Methods
| Returns      | Definition                                                         |
| ------------ | ------------------------------------------------------------------ |
| bool         | [is_num(value: Variant)](#helpers-is-num)                          |
| bool         | [is_str(value: Variant)](#helpers-is-str)                          |
| bool         | [is_valid_str(value: Variant)](#helpers-is-valid-str)              |
| String       | [make_iso_string(datetime?: Dictionary)](#helpers-make-iso-string) |
| void         | [print_dict(to_print: Dictionary)](#helpers-print-dict)            |
| void         | [save_dict(to_save: Dictionary)](#helpers-save-dict)               |
| Image        | [to_png_image(png_bytes: PoolByteArray)](#helpers-to-png-image)    |
| ImageTexture | [to_image_texture(image: Image)](#helpers-to-image-texture)        |

## Method Descriptions
* ### <a name="helpers-is-num"></a>is_num(value: Variant) -> bool
	Whether a given variable is an integer or a float.
	
	#### Examples
	```GDScript
	print(Helpers.is_num(15)) # Prints true

	print(Helpers.is_num(15.5)) # Prints true

	print(Helpers.is_num("15")) # Prints false
	```

* ### <a name="helpers-is-str"></a>is_str(value: Variant) -> bool
	Returns true if a given variable is a String
	
	#### Examples
	```GDScript
	print(Helpers.is_num(15)) # Prints false

	print(Helpers.is_num("")) # Prints true

	print(Helpers.is_num("15")) # Prints true
	```

* ### <a name="helpers-is-valid-str"></a>is_valid_str(value: Variant) -> bool
	Returns true if a given variable is a String and has length of 1 or more characters
	
	#### Examples
	```GDScript
	print(Helpers.is_valid_str("15")) # Prints true

	print(Helpers.is_valid_str("")) # Prints false
	```

* ### <a name="helpers-make-iso-str"></a>make_iso_string(datetime?: Dictionary) -> String
	Returns a ISO8601 timestamp as a String

 | Type   | Parameter | Default               | Description                                                                                                           |
 | ------ | --------- | --------------------- | --------------------------------------------------------------------------------------------------------------------- |
 | String | datetime  | OS.get_datetime(true) | A Dictionary with keys: year, month, day, weekday, dst (Daylight Savings Time), hour, minute, second. (UTC time zone) |
 |        |

* ### <a name="helpers-print-dict"></a>print_dict(to_print: Dictionary) -> void
	Pretty prints a Dictionary

	> Note: This is the same as doing `print(JSON.print(to_print, "\t"))`

* ### <a name="helpers-save-dict"></a>save_dict(to_save: Dictionary, filename?: String) -> void
Saves a Dictionary as a JSON file to the `user://` directory. This helps viewing large dictionaries which result in outpul overflow when printing.

| Type       | Parameter | Default    | Description                |
| ---------- | --------- | ---------- | -------------------------- |
| Dictionary | to_save   | REQUIRED   | The dictionary to be saved |
| String     | filename  | saved_dict | The name of the JSON file  |

> Note: `user://` directory is located at `%appdata%/Godot/app_userdata/PROJECT_NAME_HERE/`

* ### <a name="helpers-to-png-image"></a>to_png_image(png_bytes: PoolByteArray) -> Image
Converts the raw bytes of a PNG image to a Image

* ### <a name="helpers-to-image-texture"></a>to_image_texture(image: Image) -> ImageTexture
Converts an Image to a ImageTexture

<br>
<br>
<br>
<br>

> # Class: BitField
##### Inherits: None
```
Data structure that makes it easier to intract with a bitfield
```
## Description
  A base data structure which defines a bitfield to implement flags and permissions for Discord. 

## Properties
  | Type       | Name     | Defaults | Description                                         |
  | ---------- | -------- | -------- | --------------------------------------------------- |
  | int        | bitfield | 0        | The bitfield of the packed bits                     |
  | Dictionary | FLAGS    | {}       | Numeric bitfield flags (Defined in extension class) |
  

## Methods
  | Returns    | Definition                         |
  | ---------- | ---------------------------------- |
  | Bitfield   | [add(bit)](#bitfield-add)          |
  | bool       | [any(bit)](#bitfield-any)          |
  | bool       | [equals(bit)](#bitfield-equals)    |
  | bool       | [has(bit)](#bitfield-has)          |
  | Array      | [missing(bit)](#bitfield-missing)  |
  | Bitfield   | [remove(bit)](#bitfield-remove)    |
  | Dictionary | [serialize()](#bitfield-serialize) |
  | Array      | [to_array()](#bitfield-to-array)   |
  | int        | [resolve(bit)](#bitfield-resolve)  |


## Method Descriptions
* ### <a name="bitfield-add"></a>add(bit) -> Bitfield
	Adds bit to these ones.
 | Type    | Parameter | Description       |
 | ------- | --------- | ----------------- |
 | Variant | bit       | The bit(s) to add |

	> Note: Here the bit is any data that can be resolved to give a bitfield. This can be:
	> - A bit number
	> - A string flag of the bitfield
	> - An instance of `BitField`
	> - An Array of data that can be resolved to give a bitfield

* ### <a name="bitfield-any"></a>any(bit) -> bool
  Checks whether the bitfield has a bit, or any of multiple bits.
 | Type    | Parameter | Description             |
 | ------- | --------- | ----------------------- |
 | Variant | bit       | The bit(s) to check for |

* ### <a name="bitfield-equals"></a>equals(bit) -> bool
  Checks if this bitfield equals another.
 | Type    | Parameter | Description             |
 | ------- | --------- | ----------------------- |
 | Variant | bit       | The bit(s) to check for |

* ### <a name="bitfield-has"></a>has(bit) -> bool
  Checks whether the bitfield has a bit, or multiple bits.
 | Type    | Parameter | Description             |
 | ------- | --------- | ----------------------- |
 | Variant | bit       | The bit(s) to check for |

* ### <a name="bitfield-missing"></a>missing(bit) -> Array
  Returns all given bits that are missing from the bitfield.
  > Note: Implemented by the extension class.

  | Type    | Parameter | Description             |
  | ------- | --------- | ----------------------- |
  | Variant | bit       | The bit(s) to check for |

* ### <a name="bitfield-remove"></a>remove(bit) -> Bitfield
  Removes bits from these.

  | Type    | Parameter | Description             |
  | ------- | --------- | ----------------------- |
  | Variant | bit       | The bit(s) to check for |

* ### <a name="bitfield-serialize"></a>serialize() -> Dictionary
  Returns a dictionary mapping flag names to a boolean  indicating whether the bit is available.

* ### <a name="bitfield-to-array"></a>to_array() -> Array
  Returns an Array of flag names based on the bits available.

* ### <a name="bitfield-resolve"></a>resolve(bit) -> int
  Resolves bitfields to their numeric form.
  | Type    | Parameter | Description           |
  | ------- | --------- | --------------------- |
  | Variant | bit       | The bit(s) to resolve |

<br>
<br>
<br>
<br>

> # Class: MessageFlags
##### Inherits: BitField
```
Data structure that makes it easy to interact with a Message.flags bitfield.
```
## Description
  An extended data structure which defines the flags supported by a Message on Discord.

  > Note: This is a bitfield, so you can use the properties and methods of `BitField`.

<br>
<br>
<br>
<br>

> # Class: DiscordInteraction
##### Inherits: None
```
Represents a Discord interaction.
```
## Description
  Provides methods for replying, updating and follow up to interactions.

## Properties
  | Type       | Name           | Defaults | Description                                                       |
  | ---------- | -------------- | -------- | ----------------------------------------------------------------- |
  | String     | application_id | ""       | The application's id                                              |
  | String     | channel_id     | ""       | The id of the channel this interaction was sent in                |
  | String     | guild_id       | ""       | The id of the guild this interaction was sent in                  |
  | String     | id             | ""       | The interaction's id                                              |
  | Dictionary | member         | {}       | If this interaction was sent in a guild, the member which sent it |
  | Message    | message        | {}       | For components, the message they were attached to                 |
  | String     | token          | ""       | The interaction's token                                           |
  | String     | type           | ""       | The interaction's type                                            |
  | Dictionary | data           | {}       | Additional data of this interaction                               |

## Methods
  | Returns | Definition                                                                                  |
  | ------- | ------------------------------------------------------------------------------------------- |
  | Variant | [defer_reply(options: Dictionary)](#discordinteraction-defer-reply)                         |
  | Variant | [defer_update(options: Dictionary)](#discordinteraction-defer-update)                       |
  | Variant | [delete_follow_up(message: Message)](#discordinteraction-delete-follow-up)                  |
  | Variant | [delete_reply()](#discordinteraction-delete-reply)                                          |
  | Variant | [edit_follow_up(message: Message, options: Dictionary)](#discordinteraction-edit-follow-up) |
  | Variant | [edit_reply(options: Dictionary)](#discordinteraction-edit-reply)                           |
  | Message | [fetch_reply()](#discordinteraction-fetch-reply)                                            |
  | Variant | [follow_up(options: Dictionary)](#discordinteraction-follow-up)                             |
  | bool    | [in_guild()](#discordinteraction-in-guild)                                                  |
  | bool    | [is_button()](#discordinteraction-is-button)                                                |
  | bool    | [is_message_component()](#discordinteraction-is-message-component)                          |
  | bool    | [is_select_menu()](#discordinteraction-is-select-menu)                                      |
  | bool    | [is_command()](#discordinteraction-is-command)                                              |
  | bool    | [is_autocomplete()](#discordinteraction-is-autocomplete)                                    |
  | bool    | [respond_autocomplete(choices: Array)](#discordinteraction-respond-autocomplete)            |
  | Variant | [reply(options: Dictionary)](#discordinteraction-reply)                                     |
  | Variant | [update(options: Dictionary)](#discordinteraction-update)                                   |

## Method Descriptions
* ### <a name="discordinteraction-is-message-component"></a>is_message_component() -> bool
	Indicates whether this interaction is a message component.

* ### <a name="discordinteraction-is-button"></a>is_button() -> bool
	Indicates whether this interaction is a button interaction.

* ### <a name="discordinteraction-is-select-menu"></a>is_select_menu() -> bool
	Indicates whether this interaction is a select menu interaction.

* ### <a name="discordinteraction-is-command"></a>is_command() -> bool
	Indicates whether this interaction is an application command interaction.

* ### <a name="discordinteraction-is-autocomplete"></a>is_autocomplete() -> bool
	Indicates whether this interaction is an application command autocomplete interaction.

* ### <a name="discordinteraction-respond-autocomplete"></a>respond_autocomplete(choices: Array) -> bool
	Responds to an autocomplete interaction with suggested choices. Returns `true` if successful otherwise `false`.

	##### See [Discord responding to autocomplete](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-response-object-autocomplete)

	### Examples
	Always respond with two choices
	```GDScript
	# In DiscordBot.interaction_create
	if interaction.is_autocomplete():
		var data = interaction.data
		print("Autocomplete data: ", data)

		# In a real situation you would send different choices based on the current input of the user,
		# which can be found in interaction.data
		interaction.respond_autocomplete([
			ApplicationCommand.choice("Name of the choice 1", "value1"),
			ApplicationCommand.choice("Name of the choice 2", "value2"),
		])
		return
	```


* ### <a name="discordinteraction-in-guild"></a>in_guild() -> bool
	Indicates whether this interaction is received from a guild.

* ### <a name="discordinteraction-fetch-reply"></a>fetch_reply() -> Message:
	Fetches the initial reply to this interaction.

* ### <a name="discordinteraction-reply"></a>reply(options: Dictionary) -> Variant:
	Creates a reply to this interaction.
 | Type       | Parameter | Description                   |
 | ---------- | --------- | ----------------------------- |
 | Dictionary | options   | The options for the new reply |

	> Note: Here the options means the message options. Like embeds, components, content, files, etc.
	The two new keys are fetch_reply and ephemeral.

	> Note: If fetch_reply is true, the function will return a coroutine of Message otherwise the function will return true.
	
	options: Dictionary
	```GDScript
	{
		fetch_reply: bool, whether to return the new reply or not,
		ephemeral: bool, whether the reply should be ephemeral or not,
		files: Array, the files to attach to the new reply,
		embeds: Array, the embeds to attach to the new reply,
		content: String, the content of the new reply,
		components: Array, the components to attach to the new reply
	}
	```
* ### <a name="discordinteraction-edit-reply"></a>edit_reply(options: Dictionary) -> Variant:
	Edits the initial reply to this interaction.

	> Note: options is same as `DiscordInteraction.reply` options.

* ### <a name="discordinteraction-delete-reply"></a>delete_reply() -> void:
	Deletes the initial reply to this interaction.

* ### <a name="discordinteraction-defer-reply"></a>defer_reply(options: Dictionary) -> Variant:
	Defers the reply to this interaction.
	> Note: options is same as `DiscordInteraction.reply` options.

	### Examples
	Defer to send an ephemeral reply later
	```GDScript
	yield(interaction.defer_reply({"ephemeral": true}), "completed")
	```

* ### <a name="discordinteraction-update"></a>update(options: Dictionary) -> Variant:
	Updates the original message of the component on which the interaction was received on.
	> Note: options is same as `DiscordInteraction.reply` options.

	### Examples
	Remove the components from the message
	```GDScript
	yield(interaction.update({
		"components": [],
		"content": "Components are removed"
	}), "completed")
	``` 

* ### <a name="discordinteraction-follow-up"></a>follow_up(options: Dictionary) -> Variant:
	Send a follow-up message to this interaction.
	> Note: options is same as `DiscordInteraction.reply` options.

* ### <a name="discordinteraction-edit-follow-up"></a>edit_follow_up(message: Message, options: Dictionary) -> Variant:
	Edits a follow-up message to this interaction.
	> Note: options is same as `DiscordInteraction.reply` options.

 | Type    | Parameter | Description                        |
 | ------- | --------- | ---------------------------------- |
 | Message | message   | The sent follow up message to edit |

* ### <a name="discordinteraction-delete-follow-up"></a>delete_follow_up(message: Message) -> Variant:
	Deletes a follow-up message to this interaction.

 | Type    | Parameter | Description                          |
 | ------- | --------- | ------------------------------------ |
 | Message | message   | The sent follow up message to delete |

	#### Examples
	Delete a sent follow up
	```GDScript
	# inside interaction_create signal

	# Send a follow up
	var msg = yield(interaction.follow_up({"content": "This will be deleted soon"}), "completed")

	# Wait 5s
	yield(get_tree().create_timer(5), "timeout")

	# Delete the follow up
	interaction.delete_follow_up(msg)
	```

<br>
<br>
<br>
<br>

> # Class: MessageActionRow
##### Inherits: None
```
Represents an action row containing message components.
```
## Description
  Provides methods for adding and removing message compoenents from an action row.


## Properties
  | Type  | Name       | Defaults | Description                       |
  | ----- | ---------- | -------- | --------------------------------- |
  | Array | components | []       | The components in this action row |

## Methods
| Returns          | Definition                                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- |
| MessageActionRow | [add_component(component: Variant))](#messageactionrow-add-component)                                            |
| void             | [print())](#messageactionrow-print)                                                                              |
| MessageActionRow | [slice_components(index: int, delete_count: int, replace_components?: Array)](#messageactionrow-slice-component) |


## Method Descriptions
* ### <a name="messageactionrow-add-component"></a>add_component(component: Variant) -> MessageActionRow:
	Adds a component to the action row.
	> Note: The `MessageActionRow` can have a maximum of 5 components.

	> Note: The `MessageActionRow` cannot contain another `MessageActionRow`.

	#### Examples
	Create and send a MessageButton
	```GDScript
	var button = MessageButton.new().set_style(MessageButton.STYLES.DEFAULT).set_label("A")
	button.set_custom_id("primary_custom")

	var row = MessageActionRow.new().add_component(button)

	yield(bot.send(message, {
		"components": [row]
	}))
	```
* ### <a name="messageactionrow-slice-components"></a>slice_components(index: int, delete_count: int, replace_components?: Array) -> MessageActionRow:
	Removes, replaces, and inserts components in the action row.

* ### <a name="messageactionrow-print"></a>print() -> void
	Prints the MessageActionRow
	> Note: Use this instead of `print(MessageActionRow)`


<br>
<br>
<br>
<br>


> # Class: MessageButton
##### Inherits: None
##### See [Discord Button docs](https://discord.com/developers/docs/interactions/message-components#buttons)
```
Represents a button message component.
```
## Description
  Provides methods for customising a message button.


## Enums
  * ### STYLES
	```GDScript
	{
		DEFAULT,
		PRIMARY,
		SECONDARY,
		SUCCESS,
		DANGER,
		LINK
	}
	```

## Properties
  | Type       | Name      | Defaults | Description                              |
  | ---------- | --------- | -------- | ---------------------------------------- |
  | String     | custom_id | ""       | The custom_id of the button              |
  | String     | label     | ""       | The label of the button                  |
  | String     | url       | ""       | The url of the button (LINK button only) |
  | bool       | disabled  | false    | Whether the button is disabled or not    |
  | Dictionary | emoji     | {}       | The emoji of the button                  |

## Methods
| Returns       | Definition                                                              |
| ------------- | ----------------------------------------------------------------------- |
| MessageButton | [set_style(style_type: MessageButton.STYLES)](#messagebutton-set-style) |
| String        | [get_style()](#messagebutton-get-style)                                 |
| MessageButton | [set_label(new_label: String)](#messagebutton-set-label)                |
| String        | [get_label()](#messagebutton-get-label)                                 |
| MessageButton | [set_custom_id(new_custom_id: String)](#messagebutton-set-custom-id)    |
| String        | [get_custom_id()](#messagebutton-get-custom-id)                         |
| MessageButton | [set_url(new_url: String)](#messagebutton-set-url)                      |
| String        | [get_url()](#messagebutton-get-url)                                     |
| MessageButton | [set_disabled(new_value: bool)](#messagebutton-set-disabled)            |
| bool          | [get_disabled()](#messagebutton-get-disabled)                           |
| MessageButton | [set_emoji(new_emoji: Dictionary)](#messagebutton-set-emoji)            |
| Dictionary    | [get_emoji()](#messagebutton-get-emoji)                                 |
| void          | [print()](#messagebutton-print)                                         |

## Method Descriptions
* ### <a name="messagebutton-set-style"></a>set_style(style_type: MessageButton.STYLES) -> MessageButton:
	Sets the style of the button.

	#### Examples
	Set the button style to LINK
	```GDScript
	var button = MessageButton.new().set_style(MessageButton.STYLES.LINK)
	```
* ### <a name="messagebutton-get-style"></a>get_style() -> String:
	Returns the style of the button.

* ### <a name="messagebutton-set-label"></a>set_label(new_label: String) -> MessageButton:
	Sets the label of the button.

	#### Examples
	Set the button label to "Click Me"
	```GDScript
	var button = MessageButton.new().set_label("Click Me")
	```
* ### <a name="messagebutton-get-label"></a>get_label() -> String:
	Returns the label of the button.

* ### <a name="messagebutton-set-custom-id"></a>set_custom_id(new_custom_id: String) -> MessageButton:
	Sets the custom_id of the button.

	#### Examples
	Set the button custom_id to "primary_button"
	```GDScript
	var button = MessageButton.new().set_custom_id("primary_button")
	```
* ### <a name="messagebutton-get-custom-id"></a>get_custom_id() -> String:
	Returns the custom_id of the button.

* ### <a name="messagebutton-set-url"></a>set_url(new_url: String) -> MessageButton:
	Sets the url of the button.

* ### <a name="messagebutton-get-url"></a>get_url() -> String:
	Returns the url of the button.

* ### <a name="messagebutton-set-disabled"></a>set_disabled(new_value: bool) -> MessageButton:
	Sets the disabled state of the button.

* ### <a name="messagebutton-get-disabled"></a>get_disabled() -> bool:
	Returns whether the button is disabled or not.

* ### <a name="messagebutton-set-emoji"></a>set_emoji(new_emoji: Dictionary) -> MessageButton:
	Sets the emoji of the button.
	
	new_emoji: Dictionary ( See [Discord Emoji Structure](https://discord.com/developers/docs/resources/emoji#emoji-object-emoji-structure))
	```GDScript
	{
		id: Id of the custom emoji,
		name?: Name of the custom emoji
	}
	```
	> Note: This works only for Custom Emojis. The default ASCII emojis will not work.
	
	> #### Workaround for button emojis
	> If you want to use the default ASCII emojis as an emoji for the button.
	> <br>Step 1. Add the emoji you want as a custom emoji on any server
	> <br>Step 2. Get the emoji id of the custom emoji (This can be done in many ways)
	> <br>Step 3. Use this id in the id field of the `MessageButton.set_emoji()` (See examples below)  

	#### Examples
	Send a green checkmark emoji button
	```GDScript
	var checkmark_button = MessageButton.new()
	checkmark_button.set_style(MessageButton.STYLES.SECONDARY)
	checkmark_button.set_custom_id("abcde")
	checkmark_button.set_emoji({"id": "556051807504433152"}) # This id is a custom emoji id on the 3ddelano Cafe server

	var row = MessageActionRow.new().add_component(checkmark_button)
	bot.send(message.channel_id, {
		"content": "This is a emoji button",
		"components": [row]
	})
	```

	Send an animated parrot emoji button
	```GDScript
	var parrot_button = MessageButton.new()
	parrot_button.set_style(MessageButton.STYLES.SECONDARY)
	parrot_button.set_custom_id("abcdefgh")
	parrot_button.set_emoji({"id": "565171769187500032"}) # This id is a custom animated emoji id on the 3ddelano Cafe server

	var row = MessageActionRow.new().add_component(parrot_button)
	bot.send(message.channel_id, {
		"content": "This is an animated emoji button",
		"components": [row]
	})
	```

* ### <a name="messagebutton-get-emoji"></a>get_emoji() -> Dictionary:
	Get the emoji of the button if it has one.

* ### <a name="messagebutton-print"></a>print() -> void:
	Prints the MessageButton.
	> Note: Use this instead of `print(MessageButton)`

## Handling MessageButton Interactions
MessageButton interactions are received via the `DiscordBot.interaction_create` signal.

```GDScript
func _on_discordbot_interaction_create(bot, interaction: DiscordInteraction):
	# Make sure the interaction is only from a MessageButton
	if interaction.is_button():
		var custom_id = interaction.data.custom_id # Get the custom_id of the button

		match custom_id:
			"my_button1":
				# Handle my_button1 logic here
				interaction.reply({
					"content": "You pressed my_button1"
				})

			"other_button2":
				# Handle other_button2 logic here
				pass
		return
```


<br>
<br>
<br>
<br>


> # Class: SelectMenu
##### Inherits: None
##### See [Discord SelectMenu docs](https://discord.com/developers/docs/interactions/message-components#select-menus)
```
Represents a select menu component.
```
## Description
  Provides methods for customising a select menu.

## Properties
  | Type   | Name         | Defaults | Description                                         |
  | ------ | ------------ | -------- | --------------------------------------------------- |
  | String | custom_id    | ""       | The custom_id of the menu                           |
  | Array  | options      | []       | The options of this menu                            |
  | String | placeholder? | ""       | Optional placeholder to show if nothing is selected |
  | int    | min_values?  | 1        | Minimum items that must be chosen                   |
  | int    | max_values?  | 1        | Maximum items that must be chosen                   |
  | bool   | disabled     | false    | Whether the menu is disabled or not                 |

## Methods
| Returns    | Definition                                                                           |
| ---------- | ------------------------------------------------------------------------------------ |
| SelectMenu | [set_custom_id(new_custom_id: String)](#selectmenu-set-custom-id)                    |
| String     | [get_custom_id()](#selectmenu-get-custom-id)                                         |
| SelectMenu | [add_option(value: String, label: String, data: Dictionary)](#selectmenu-add-option) |
| SelectMenu | [set_options(options: Array)](#selectmenu-set-options)                               |
| Array      | [get_options()](#selectmenu-get-options)                                             |
| SelectMenu | [set_placeholder(new_placeholder: String)](#selectmenu-set-placeholder)              |
| String     | [get_placeholder()](#selectmenu-get-placeholder)                                     |
| SelectMenu | [set_min_values(new_min_values: int)](#selectmenu-set-min-values)                    |
| int        | [get_min_values()](#selectmenu-get-min-values)                                       |
| SelectMenu | [set_max_values(new_max_values: int)](#selectmenu-set-max-values)                    |
| int        | [get_max_values()](#selectmenu-get-max-values)                                       |
| SelectMenu | [set_disabled(new_value: bool)](#selectmenu-set-disabled)                            |
| bool       | [get_disabled()](#selectmenu-get-disabled)                                           |
| void       | [print()](#selectmenu-print)                                                         |

## Method Descriptions
* ### <a name="selectmenu-set-custom-id"></a>set_custom_id(new_custom_id: String) -> SelectMenu:
	Sets the custom_id of the menu.

* ### <a name="selectmenu-get-custom-id"></a>get_custom_id() -> String:
	Returns the custom_id of the menu.

* ### <a name="selectmenu-add-option"></a>add_option(value: String, label: String, data?: Dictionary) -> SelectMenu:
	Add an option to the menu.

	##### See [Discord SelectMenu option docs](https://discord.com/developers/docs/interactions/message-components#select-menu-object-select-option-structure)
	value - The dev-defined value of the option<br>
	label - The user-facing name of the option<br>
	data - Optional data for the option<br>
	```GDScript
	{
		# Only custom emojis are supported
		emoji: {
			id: "ID_OF_CUSTOM_EMOJI"
		},
		"description": String # Description of the option
		"default": bool # Whether the option is selected by default
	}
	```
	
	#### Examples
	Send a menu with a single option
	```GDScript
	var menu = SelectMenu.new().set_custom_id("menu1")
	menu.set_placeholder("Select an option")

	menu.add_option("my_custom_option", "Buy a Parrot", {
		"description": "This is a nice parrot!",
		"emoji": {"id": "565171769187500032"}, # Animated parrot emoji
	})

	var row = MessageActionRow.new().add_component(menu)
	bot.send(message, {
		"content": "Choose an item from the menu:",
		"components": [row]
	})
	```

	Send a multi-select menu
	```GDScript
	var menu = SelectMenu.new().set_custom_id("menu1")
	menu.set_placeholder("Select an option")

	# Add first option
	menu.add_option("parrot_option", "Buy a Parrot", {
		"description": "This is a nice parrot!",
		"emoji": {"id": "565171769187500032"}, # Animated parrot emoji
	})

	# Add second option
	menu.add_option("green_checkmark_option", "A checkmark", {
		"description": "A nice green checkmark",
		"emoji": {"id": "556051807504433152"} # Green checkmark emoji
	})

	# Set the max selectable items to 2
	menu.set_max_values(2)

	var row = MessageActionRow.new().add_component(menu)
	bot.send(message, {
		"content": "Choose item(s) from the menu:",
		"components": [row]
	})
	```

* ### <a name="selectmenu-set-options"></a>set_options(new_options: Array) -> SelectMenu:
	(For advanced users)<br>
	Directly set the options of the menu by providing a Array of SelectMenu option.

* ### <a name="selectmenu-get-options"></a>get_options() -> Array:
	Returns the options of the menu.

* ### <a name="selectmenu-set-placeholder"></a>set_placeholder(new_placeholder: String) -> SelectMenu:
	Sets the placeholder of the menu.

* ### <a name="selectmenu-get-placeholder"></a>get_placeholder() -> String:
	Returns the placeholder of the menu.

* ### <a name="selectmenu-set-min-values"></a>set_min_values(new_min_values: int) -> SelectMenu:
	Sets the min_values of the menu.

* ### <a name="selectmenu-get-min-values"></a>get_min_values() -> int:
	Returns the min_values of the menu.

* ### <a name="selectmenu-set-max-values"></a>set_max_values(new_max_values: int) -> SelectMenu:
	Sets the max_values of the menu.

* ### <a name="selectmenu-get-max-values"></a>get_max_values() -> int:
	Returns the max_values of the menu.

* ### <a name="selectmenu-set-disabled"></a>set_disabled(new_value: bool) -> SelectMenu:
	Sets the disabled state of the menu.

* ### <a name="selectmenu-get-disabled"></a>get_disabled() -> bool:
	Returns whether the menu is disabled or not.

* ### <a name="selectmenu-print"></a>print() -> void:
	Prints the SelectMenu.
	> Note: Use this instead of `print(SelectMenu)`

## Handling SelectMenu Interactions
SelectMenu interactions are received via the `DiscordBot.interaction_create` signal.

```GDScript
func _on_discordbot_interaction_create(bot, interaction: DiscordInteraction):
	# Make sure the interaction is only from a SelectMenu
	if interaction.is_select_menu():
		var custom_id = interaction.data.custom_id # Get the custom_id of the menu
		var values = interaction.data.values # Get the selected options

		match custom_id:
			"menu1":
				# Handle menu1 logic here
				var msg = "You selected `" + PoolStringArray(values).join("`, `") + '`'
				interaction.reply({
					"content": msg
				})

			"menu2":
				# Handle menu2 logic here
				pass
		return
```


<br>
<br>
<br>
<br>


> # Class: ApplicationCommand
##### Inherits: None
##### See [Discord ApplicationCommand docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-structure)
```
Represents a Discord application command.
```
## Description
  Provides an interface to make and respond to Discord application commands.

## Properties
  | Type   | Name               | Defaults | Description                                                                  |
  | ------ | ------------------ | -------- | ---------------------------------------------------------------------------- |
  | String | name               | ""       | The name of this command                                                     |
  | String | description        | ""       | The description of this command                                              |
  | int    | type?              | 1        | The type of the command (one of 1, 2, 3)                                     |
  | String | id                 | ""       | The id of the command                                                        |
  | String | application_id     | ""       | The id of the parent application                                             |
  | String | guild_id?          | ""       | The guild id of the command, if not global                                   |
  | Array  | options            | []       | The parameters for the command (only for `CHAT_INPUT` commands)              |
  | bool   | default_permission | true     | Whether the command is enabled by default                                    |
  | String | version            | ""       | Autoincrementing version identifier updated during substantial record hanges |

## Methods
| Returns             | Definition                                                                                                                              |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| String              | [get_id()](#applicationcommand-get-id)                                                                                                  |
| String              | [get_type()](#applicationcommand-get-type)                                                                                              |
| ApplicationCommand  | [set_type(new_type: String)](#applicationcommand-set-type)                                                                              |
| String              | [get_application_id()](#applicationcommand-get-application-id)                                                                          |
| ApplicationCommand  | [set_name(new_name: String)](#applicationcommand-set-name)                                                                              |
| String              | [get_name()](#applicationcommand-get-name)                                                                                              |
| ApplicationCommand  | [set_description(new_description: String)](#applicationcommand-set-description)                                                         |
| String              | [get_description()](#applicationcommand-get-description)                                                                                |
| String              | [get_guild_id()](#applicationcommand-get-guild-id)                                                                                      |
| ApplicationCommand  | [set_options(new_options: Array\<Dictionary\>)](#applicationcommand-set-options)                                                        |
| Array\<Dictionary\> | [get_options()](#applicationcommand-get-options)                                                                                        |
| ApplicationCommand  | [add_option(option_data: Dictionary)](#applicationcommand-add-option)                                                                   |
| Dictionary          | [`static` sub_command_option(name: String, description: String, data?: Dictionary)](#applicationcommand-sub-command-option)             |
| Dictionary          | [`static` sub_command_group_option(name: String, description: String, data?: Dictionary)](#applicationcommand-sub-command-group-option) |
| Dictionary          | [`static` string_option(name: String, description: String, data?: Dictionary)](#applicationcommand-string-option)                       |
| Dictionary          | [`static` integer_option(name: String, description: String, data?: Dictionary)](#applicationcommand-integer-option)                     |
| Dictionary          | [`static` boolean_option(name: String, description: String, data?: Dictionary)](#applicationcommand-boolean-option)                     |
| Dictionary          | [`static` user_option(name: String, description: String, data?: Dictionary)](#applicationcommand-user-option)                           |
| Dictionary          | [`static` channel_option(name: String, description: String, data?: Dictionary)](#applicationcommand-channel-option)                     |
| Dictionary          | [`static` role_option(name: String, description: String, data?: Dictionary)](#applicationcommand-role-option)                           |
| Dictionary          | [`static` mentionable_option(name: String, description: String, data?: Dictionary)](#applicationcommand-mentionable-option)             |
| Dictionary          | [`static` number_option(name: String, description: String, data?: Dictionary)](#applicationcommand-number-option)                       |
| Dictionary          | [`static` choice(name: String, value: Variant)](#applicationcommand-choice)                                                             |
| Dictionary          | [print()](#applicationcommand-print)                                                                                                    |

## Method Descriptions
* ### <a name="applicationcommand-get-id"></a>get_id() -> String:
	Returns the id of the command.

* ### <a name="applicationcommand-get-type"></a>get_type() -> String:
	Returns the type of the menu. One of (`CHAT_INPUT`, `MESSAGE` or `USER`)

* ### <a name="applicationcommand-set-type"></a>set_type(new_type: String) -> ApplicationCommand:
	##### See [Discord application command types docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-types)
	Sets the type of this command.

* ### <a name="applicationcommand-get-application-id"></a>get_application_id() -> String:
	Returns the application_id of the parent application.

* ### <a name="applicationcommand-set-name"></a>set_name(new_name: String) -> ApplicationCommand:
	Sets the name of the command.

* ### <a name="applicationcommand-get-name"></a>get_name() -> String:
	Returns the name of the command.

* ### <a name="applicationcommand-set-description"></a>set_description(new_description: String) -> ApplicationCommand:
	Sets the description of the command.

* ### <a name="applicationcommand-get-description"></a>get_description() -> String:
	Returns the description of the command.

* ### <a name="applicationcommand-get-guild-id"></a>get_guild_id() -> String:
	Returns the guild_id of the command.


* ### <a name="applicationcommand-set-options"></a>set_options(new_options: Array\<Dictionary\>) -> ApplicationCommand:
	(For advanced users)<br>
	Directly set the options of the command by passing an Array of Dictionary options.

	> Note: Use ApplicationCommand.add_option() instead for easier usage.

	#### Examples
	Set the options to a single option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("test").set_description("Testing description")
	cmd1.set_options([
		{
			"type": 3,
			"name": "string-option",
			"description": "This is a string option"
		}
	])
	```

* ### <a name="applicationcommand-get-options"></a>get_options() -> Array\<Dictionary\>:
	Returns the options of the command.


* ### <a name="applicationcommand-add-option"></a>add_option(option_data: Dictionary) -> ApplicationCommand:
	Easy way to add options to the command.

	option_data: Dictionary containing the option data

	To get the `option_data` use any of the static option generator methods like `sub_command_option()`, `sub_command_group_option()`, `string_option()`, `integer_option()`, `boolean_option()`, `user_option()`, `channel_option()`, `role_option()`, `mentionable_option()` or `number_option()` of the `ApplicationCommand` class.

	#### Examples
	Add a string option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("view").set_description("View an item.")
	cmd1.add_option(ApplicationCommand.string_option("item", "Name of the item to view"))
	```

	Add a user option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("donate").set_description("Give someone money.")
	cmd1.add_option(ApplicationCommand.user_option("user", "The person to donate to.", {
		# Make this option compulsory
		"required": true
	}))
	```

	Add a channel option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("notify").set_description("Change the notification channel.")
	cmd1.add_option(ApplicationCommand.channel_option("channel", "The channel where to send the notifications.", {
		# Make this option compulsory
		"required": true
	}))
	```

	Add an autocompleted string option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("autocomplete-testing").set_description("Autocomplete command test.")
	cmd1.add_option(ApplicationCommand.string_option("autocomplete-option", "This is an autocompleted option", {
		"autocomplete": true,
		"required": true
	}))

	# Then to respond to the autocomplete, in the DiscordBot.interaction_create
	if interaction.is_autocomplete():
		print("autocomplete data ", interaction.data)
		interaction.respond_autocomplete([
			ApplicationCommand.choice("This is autocompleted choice 1", "autocomplete_choice_1")
			ApplicationCommand.choice("This is autocompleted choice 2", "autocomplete_choice_2")
			ApplicationCommand.choice("This is autocompleted choice 3", "autocomplete_choice_3")
		])
		return

	```

* ### <a name="applicationcommand-sub-command-option"></a>sub_command_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a sub command option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)

* ### <a name="applicationcommand-sub-command-group-option"></a>sub_command_group_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a sub command group option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)

	#### Examples
	Add a sub command group with two sub commands
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("market").set_description("Buy or sell items.")
	
	# Add a sub command group
	cmd1.add_option(ApplicationCommand.sub_commang_group("items", "Buy or sell items", {
		"options": [
			# Add first sub command
			ApplicationCommand.sub_command_option("buy", "Buy an item"),
			# Add second sub command
			ApplicationCommand.sub_command_option("sell", "Sell an item")
		]
	}))
	```

* ### <a name="applicationcommand-string-option"></a>string_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a string option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)
	
	#### Examples
	Add a single string option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("set-country").set_description("Sets your country.")
	cmd1.add_option(ApplicationCommand.string_option("country", "The country name", {
		# Make this option compulsory
		"required": true
	}))
	```

	Add multiple string options
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("set-location").set_description("Sets your location.")
	cmd1.add_option(ApplicationCommand.string_option("continent", "The name of the continent", {
		# Make this option compulsory
		"required": true,
		# Provide a fixed set of choices to choose from
		"choices": [
			ApplicationCommand.choice("Asia", "asia"),
			ApplicationCommand.choice("Europe", "europe"),
			ApplicationCommand.choice("South America", "south-america"),
			ApplicationCommand.choice("North America", "north-america"),
			ApplicationCommand.choice("Antartica", "antartica"),
			ApplicationCommand.choice("Africa", "africa"),
			ApplicationCommand.choice("Oceania", "oceania"),
		]
	}))

	cmd1.add_option(ApplicationCommand.string_option("country", "The name of the country", {
		"autocomplete": true
	}))
	
	```

* ### <a name="applicationcommand-integer-option"></a>integer_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a integer option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)
	
	#### Examples
	Add a single integer option (with min and max values)
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("set-age").set_description("Sets your age.")
	cmd1.add_option(ApplicationCommand.integer_option("age", "The value of your age", {
		"required": true,
		"min_value": 13, # Minimum value
		"max_value": 120 # Maximum value
	}))
	```

* ### <a name="applicationcommand-boolean-option"></a>boolean_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a boolean option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)
	
	#### Examples
	Add a single boolean option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("set-afk").set_description("Set whether you are AFK.")
	cmd1.add_option(ApplicationCommand.boolean_option("afk", "Set to True if you are AFK"))
	```

* ### <a name="applicationcommand-user-option"></a>user_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a user option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)
	
	#### Examples
	Add a single user option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("profile").set_description("Shows the user profile.")
	cmd1.add_option(ApplicationCommand.user_option("user", "The user whose profile to show"))
	```

* ### <a name="applicationcommand-channel-option"></a>channel_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a channel option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)
	
	#### Examples
	Add a single channel option
	```GDScript
	var cmd1 = ApplicationCommand.new().set_name("set-logs").set_description("Set the channel to send logs.")
	cmd1.add_option(ApplicationCommand.channel_option("channel", "The channel where to send logs", {
		# Allow only guild text channels
		"channel_types": ["GUILD_TEXT"]
	}))
	```

* ### <a name="applicationcommand-role-option"></a>role_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a role option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)


* ### <a name="applicationcommand-mentionable-option"></a>mentionable_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a mentionable option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)

* ### <a name="applicationcommand-number-option"></a>number_option(name: String, description: String, data?: Dictionary) -> Dictionary:
	Generates data for a number option.

	data: Optional data for the option
	##### See [Discord application command option docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure)


* ### <a name="applicationcommand-choice"></a>choice(name: String, value: Variant) -> Dictionary:
	Generates data for a command option choice.

	##### See [Discord application command option choice docs](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-choice-structure)

	#### Examples
	Choices for a string option
	```GDScript
	ApplicationCommand.choice("A red apple", "apple")
	ApplicationCommand.choice("A ripe banana", "banana")
	...
	```

	Choices for a integer option
	```GDScript
	ApplicationCommand.choice("One", 1)
	ApplicationCommand.choice("Two", 2)
	ApplicationCommand.choice("Dozen", 12)
	...
	```

	Choices for a number option
	```GDScript
	ApplicationCommand.choice("Half", 0.5)
	ApplicationCommand.choice("Quarter", 0.25)
	ApplicationCommand.choice("One and a half", 1.5)
	...
	```

* ### <a name="applicationcommand-print"></a>print() -> void:
	Prints the ApplicationCommand.
	> Note: Use this instead of `print(Message)`Generates data for a command option choice.


## Registering Application Commands

##### See [Discord registering a command docs](https://discord.com/developers/docs/interactions/application-commands#registering-a-command)

Use the `DiscordBot.register_command()` and `DiscordBot.register_commands()` methods to register commands.

> Note: While developing commands it's better to use guild level commands since they update instantly while global commands take upto 1hr to update.

#### Examples
Making a `MESSAGE` command
```GDScript
var cmd1 = ApplicationCommand.new().set_type("MESSAGE").set_name("Bookmark this message")
bot.register_command(cmd1)
```

Making a `USER` command
```GDScript
var cmd1 = ApplicationCommand.new().set_type("USEr").set_name("High five this user")
bot.register_command(cmd1)
```

## Responding to Application Commands

Application commands will fire the `DiscordBot.interaction_create` signal.

#### Examples
Respond to an application command
```GDScript
# In the DiscordBot.interaction_create
if interaction.is_command():
	print("received command: ", interaction.data)
	var command_data = interaction.data
	
	var type = command_data.type
	print("command was of " + type + " type")

	match command_data.name:
		"ping":
			interaction.reply({
				"embeds": [
					MessageEmbed.new().set_title("Pong!")
				]
			})

		"long":
			# Incase your processing requires more than 3s, you can use defer_reply()
			interaction.defer_reply()
			yield(get_tree().create_timer(5), "timeout") # Fake delay of 5s
			interaction.edit_reply({
				"content": "After processing for 5s the reply is edited!" 
			})

		"test":
			interaction.reply({
				"content": "Received command: test. But logic is not implemented.",
			})

	return
```

#### [Goto Top](#__goto-top)
