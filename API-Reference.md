- [Functions](#functions)
- [Classes](#classes)
	- [`SlashBot`](#slashbot)
		- [Constructor Arguments](#constructor-arguments)
		- [Attributes](#attributes)
			- [`app_info`](#app_info)
			- [`slash`](#slash)
		- [Methods](#methods)
			- [`slash_cmd`](#slash_cmd)
			- [`add_slash`](#add_slash)
			- [`slash_group`](#slash_group)
			- [`add_slash_group`](#add_slash_group)
			- [`add_slash_cog`](#add_slash_cog)
	- [`Command`](#command)
		- [Constructor Arguments](#constructor-arguments-1)
			- [`check`](#check)
		- [Attributes](#attributes-1)
			- [`coro`](#coro)
			- [`name`](#name)
			- [`qualname`](#qualname)
			- [`description`](#description)
			- [`id`](#id)
			- [`guild_id`](#guild_id)
			- [`options`](#options)
			- [`parent`](#parent)
		- [Methods](#methods-1)
			- [`check`](#check-1)
	- [`Group`](#group)
		- [Constructor Arguments](#constructor-arguments-2)
		- [Attributes](#attributes-2)
			- [`coro`](#coro-1)
			- [`in_addition`](#in_addition)
			- [`slash`](#slash-1)
		- [Methods](#methods-2)
	- [`Option`](#option)
		- [Constructor Arguments](#constructor-arguments-3)
			- [`description`](#description-1)
			- [`type`](#type)
			- [`name`](#name-1)
			- [`default`](#default)
			- [`required`](#required)
			- [`choices`](#choices)
		- [Attributes](#attributes-3)
		- [Methods](#methods-3)
	- [`Choice`](#choice)
		- [Constructor Arguments](#constructor-arguments-4)
			- [`name`](#name-2)
			- [`value`](#value)
		- [Attributes](#attributes-4)
		- [Methods](#methods-4)
			- [`from_data`](#from_data)
	- [`Context`](#context)
		- [Attributes](#attributes-5)
			- [`id`](#id-1)
			- [`guild`](#guild)
			- [`channel`](#channel)
			- [`author`](#author)
			- [`command`](#command-1)
			- [`options`](#options-1)
			- [`me`](#me)
			- [`client`](#client)
			- [`webhook`](#webhook)
		- [Methods](#methods-5)
			- [`respond`](#respond)
			- [`delete`](#delete)
			- [`send`](#send)
- [Enumerations](#enumerations)
	- [`ApplicationCommandOptionType`](#applicationcommandoptiontype)
			- [`SUB_COMMAND`](#sub_command)
			- [`SUB_COMMAND_GROUP`](#sub_command_group)
			- [`STRING`](#string)
			- [`INTEGER`](#integer)
			- [`BOOLEAN`](#boolean)
			- [`USER`](#user)
			- [`CHANNEL`](#channel-1)
			- [`ROLE`](#role)
	- [`InteractionResponseType`](#interactionresponsetype)
			- [`Pong`](#pong)
			- [`Acknowledge`](#acknowledge)
			- [`ChannelMessage`](#channelmessage)
			- [`ChannelMessageWithSource`](#channelmessagewithsource)
			- [`AcknowledgeWithSource`](#acknowledgewithsource)
	- [`MessageFlags`](#messageflags)
			- [`CROSSPOSTED`](#crossposted)
			- [`IS_CROSSPOST`](#is_crosspost)
			- [`SUPPRESS_EMBEDS`](#suppress_embeds)
			- [`SOURCE_MESSAGE_DELETED`](#source_message_deleted)
			- [`URGENT`](#urgent)
			- [`HAS_THREAD`](#has_thread)
			- [`EPHEMERAL`](#ephemeral)

# Functions
* <span id="cmd"> </span>@`discord.ext.slash.`**`cmd`**(`**kwargs`)
<br/>Decorator that transforms a coroutine into a [`Command`][cmd], passing through `kwargs`.
* <span id="group"> </span>@`discord.ext.slash.`**`group`**(`**kwargs`)
<br/>Decorator that transforms a coroutine into a [`Group`][grp], passing through `kwargs`.

# Classes
## `SlashBot`
_class_ `discord.ext.slash.`**`SlashBot`**(`debug_guild=None`, `**kwargs`)
<br/>       A bot that supports slash commands.

### Constructor Arguments
All arguments passed to [`discord.ext.commands.Bot`][Bot] are valid as well.
* **`debug_guild`** &mdash; While testing your bot, it may be useful to have instant command updates for global commands. Setting this to a guild ID will redirect all global commands to commands specific to that guild. Once in production, set this to `None` or do not set it at all.

### Attributes
#### `app_info`
* **`app_info`** (Optional[[`AppInfo`][AppInfo]])
<br/>Cached output of [`application_info()`][appl_info]. Might not even be present until [`on_ready`][on_ready] has fired at least once.
#### `slash`
* **`slash`** ([`set`][set])
<br/>All **top-level** [`Command`][cmd]s and [`Group`][grp]s currently registered *in code*.

### Methods
#### `slash_cmd`
* @**`slash_cmd`**(`**kwargs`)
<br/>A shortcut decorator (called with parentheses) that creates a [`Command`][cmd], passing the `kwargs` through, and adds it to the command set via [`slash`][slash]`.add()`.
#### `add_slash`
* **`add_slash`**(`func`, `**kwargs`)
<br/>Non-decorator form of [`slash_cmd`](#slash_cmd).
  * **`func`** ([coroutine][coro]) &mdash; the coroutine
#### `slash_group`
* @**`slash_group`**(`**kwargs`)
<br/>A shortcut decorator (called with parentheses) that creates a [`Group`][grp], passing the `kwargs` through, and adds it to the command set via [`slash`][slash]`.add()`.
#### `add_slash_group`
* **`add_slash_group`**(`func`, `**kwargs`)
<br/>Non-decorator form of [`slash_group`](#slash_group)
  * **`func`** ([coroutine][coro]) &mdash; the coroutine
#### `add_slash_cog`
* **`add_slash_cog`**(`cog`)
<br/>Adds all attributes of `cog` that are instances of [`Command`][cmd] or [`Group`][grp].
  * **`cog`** (Any) &mdash; the object/class/anything containing commands and groups

## `Command`
_class_ `discord.ext.slash.`**`Command`**(`coro`, `**kwargs`)
<br/>       A slash command.

### Constructor Arguments
See [attributes](#attributes-1) for most of them

#### `check`
* **`check`** ([coroutine][coro])
<br/>A coroutine to run before calling the command. If it returns `False` (not falsy, `False`) then the command is not run.

### Attributes
#### `coro`
* **`coro`** ([coroutine][coro])
<br/>Required &mdash; The coroutine that is executed when the command is called.
#### `name`
* **`name`** ([`str`][str])
<br/>The name of the command.
#### `qualname`
* **`qualname`** ([`str`][str])
<br/>The fully qualified name of the command, including names of parent groups.
#### `description`
* **`description`** ([`str`][str])
<br/>The description of the command, shown to users under the name.
#### `id`
* **`id`** (Optional[[`int`][int]])
<br/>The unique command ID. Can be None when the command is not yet synced with Discord, or when the command is not a top-level command.
#### `guild_id`
* **`guild_id`** (Optional[[`int`][int]])
<br/>If specified, the command is a guild command for this guild. Otherwise, it is a global command.
#### `options`
* **`options`** (Mapping[[`str`][str], [`Option`][opt]])
<br/>Options that the command takes. (Not passable as a parameter.)
#### `parent`
* **`parent`** (Optional[[`Group`][grp]])
<br/>The (sub)command group that contains this command.

### Methods
#### `check`
* @**`check`**
<br/>A decorator that sets the coroutine as the check for the command.

## `Group`
_class_ `discord.ext.slash.`**`Group`**(`coro`, `**kwargs`)
<br/>       A group of slash commands.

### Constructor Arguments
See [attributes](#attributes-2)

### Attributes
Same as [`Command`][cmd], with the following differences:
#### `coro`
* **`coro`** ([coroutine][coro])
<br/>Required &mdash; Callback invoked when this group is called. (Base groups cannot currently be called, but it will become possible at some point: [discord-api-docs#2393 (comment)](https://github.com/discord/discord-api-docs/issues/2393#issuecomment-761164588))
#### `in_addition`
* **`in_addition`** ([`bool`][bool])
<br/>If `True`, `coro` is invoked before child commands are. If `False`, `coro` is only invoked when calling the base group.
#### `slash`
* **`slash`** (Mapping[[`str`][str], Union[[`Group`][grp], [`Command`][cmd]]])
<br/>Mapping of name to subcommand/group.

### Methods
Same decorators and `add_*` methods as [`SlashBot`](#methods) minus [`add_slash_cog`](#add_slash_cog)

## `Option`
_class_ `discord.ext.slash.`**`Option`**(`description`, `type`=[`STRING`](#STRING), `**kwargs`)
<br/>       An option passed to a [`Command`][cmd]

### Constructor Arguments
#### `description`
* **`description`** ([`str`][str])
<br/>Required &mdash; The description of the option, displayed to users.
#### `type`
* **`type`** ([`ApplicationCommandOptionType`][opttype])
<br/>The data type of the option. This defaults to [`ApplicationCommandOptionType.STRING`](#STRING).
#### `name`
* **`name`** ([`str`][str])
<br/>The name of the option, if it needs to be different from the function argument name.
#### `default`
* **`default`** ([`bool`][bool])
<br/>No idea what this does. [It doesn't work anyway.](https://github.com/discord/discord-api-docs/issues/2393) This library will receive an update when this option becomes functional.
#### `required`
* **`required`** ([`bool`][bool])
<br/>If `True`, failing to specify this option will result in the command not being invoked by Discord. This defaults to `False`.
#### `choices`
* **`choices`** (Optional[Iterable[Union[[`str`][str], Mapping[[`str`][str], [`str`][str]], [`Choice`](#choice)]]])
<br/>If specified, only these choices are allowed for this option. Items of the iterable are passed through [`Choice.from_data()`](#from_data).

### Attributes
Same as constructor arguments.

### Methods
None

## `Choice`
_class_ `discord.ext.slash.`**`Choice`**(`name`, `value`)
<br/>       A single choice for an option's value.

### Constructor Arguments
#### `name`
* **`name`** ([`str`][str])
<br/>The value of the choice that is displayed *to the user*.
#### `value`
* **`value`** ([`str`][str])
<br/>The value of the choice that is displayed *to the application*.

### Attributes
Same as constructor arguments.

### Methods
#### `from_data`
* *`classmethod`* **`from_data`**(`data`)
<br/>Create a Choice from more arbitrary data. A [`str`][str] value will be doubled into [`name`](#name-3) and [`value`](#value); a mapping will be `**`ed into the constructor; a Choice will be passed through.
  * **`data`** (Union[[`str`][str], Mapping[[`str`][str], [`str`][str]], [`Choice`](#choice)]) &mdash; the data to convert from

## `Context`
_class_ `discord.ext.slash.`**`Context`**/**`Interaction`**
<br/>       The context surrounding an interaction. Not meant to be manually instantiated

### Attributes
#### `id`
* **`id`** ([`int`][int])
<br/>The interaction ID.
#### `guild`
* **`guild`** (Union[[`discord.Guild`][guild], [`discord.Object`][obj]])
<br/>The guild where the interaction took place. Can be an Object with only the [`id`](#id) attribute available if the client is not in the guild.
#### `channel`
* **`channel`** (Union[[`discord.TextChannel`][channel], [`discord.Object`][obj]])
<br/>The channel where the command was run. Same deal with Object.
#### `author`
* **`author`** ([`discord.Member`][member])
<br/>The member who ran the command. If [`guild`](#guild) is an Object, this will be a partial Member object for which many methods that require the guild will break, and should not be relied upon.
#### `command`
* **`command`** ([`Command`][cmd])
<br/>The command that was run.
#### `options`
* **`options`** (Mapping[[`str`][str], Union[[`str`][str], [`int`][int], [`bool`][bool], [`discord.Member`][member], [`discord.TextChannel`][channel], [`discord.Role`][role], [`discord.Object`][obj]]])
<br/>Mapping of names to values of options that actually will be passed/have been passed to the command.
#### `me`
* **`me`** (Optional[[`discord.Member`][member]])
<br/>The client, as a `Member` in this context. Can be `None` if the client is not in the guild.
#### `client`
* **`client`** ([`SlashBot`](#slashbot))
<br/>The bot.
#### `webhook`
* **`webhook`** ([`discord.Webhook`][webhook])
<br/>Webhook used for sending followup messages. `None` until the interaction response itself has been sent. Valid for 15 minutes.

### Methods
#### `respond`
* *await* **`respond`**(`content`=`''`, `*`, `embeds`=`None`, `allowed_mentions`=`None`, rtype=[`InteractionResponseType.ChannelMessageWithSource`](#channelmessagewithsource))
<br/>Respond to the interaction. If called again, edits the response. Parameters have the same meaning as [`discord.Webhook.send`](https://discordpy.readthedocs.io/en/latest/api.html#discord.Webhook.send) besides:
* **`rtype`** &mdash; the type of response to send (only considered for sending, not editing) (see [`InteractionResponseType`](#interactionresponsetype))
#### `delete`
* *await* **`delete`**()
<br/>Delete the original interaction response message.
#### `send`
* *await* **`send`**(`*args`, `**kwargs`)
<br/>Send a message in the channel where the command was run. This is the only method that works after the interaction token has expired (15 minutes), but it only works if the client is present in the server as a bot user. Parameters are forwarded to [`discord.TextChannel.send`](https://discordpy.readthedocs.io/en/latest/api.html#discord.TextChannel.send).

# Enumerations
## `ApplicationCommandOptionType`
Possible types for [`Command`][cmd] [`Option`][opt]s to be.

#### `SUB_COMMAND`
`1`. Marks a sub-[`Command`][cmd]. Included only for completion - using this in normal code would cause problems.
#### `SUB_COMMAND_GROUP`
`2`. Marks a [`Group`][grp]. Same note as above.
#### `STRING`
`3`. Options of this type are passed as [`str`][str].
#### `INTEGER`
`4`. Options of this type are passed as [`int`][int].
#### `BOOLEAN`
`5`. Options of this type are passed as [`bool`][bool].
#### `USER`
`6`. Options of this type are passed as [`discord.Member`][member] or [`discord.Object`][obj].
#### `CHANNEL`
`7`. Options of this type are passed as [`discord.TextChannel`][channel] or [`discord.Object`][obj].
#### `ROLE`
`8`. Options of this type are passed as [`discord.Role`][role] or [`discord.Object`][obj].

## `InteractionResponseType`
Possible ways to respond to an interaction.

#### `Pong`
`1`. Only used to ACK a Ping, which only happens on a webhook. This library uses the gateway. Included only for completeness.
#### `Acknowledge`
`2`. ACK an interaction without sending a message and without showing user input. Probably best for debugging commands, or commands that only have server-side effects.
#### `ChannelMessage`
`3`. Respond with a message, but don't show user input. Probably best for admin commands.
#### `ChannelMessageWithSource`
`4`. Respond with a message, and show user input. Default.
#### `AcknowledgeWithSource`
`5`. Show user input, but do nothing else. Best for regular commands that require no response.

## `MessageFlags`
Discord [message flags][flags].
#### `CROSSPOSTED`
`1 << 0`
> this message has been published to subscribed channels (via Channel Following)
#### `IS_CROSSPOST`
`1 << 1`
> this message originated from a message in another channel (via Channel Following
#### `SUPPRESS_EMBEDS`
`1 << 2`
> do not include any embeds when serializing this message
#### `SOURCE_MESSAGE_DELETED`
`1 << 3`
> the source message for this crosspost has been deleted (via Channel Following)
#### `URGENT`
`1 << 4`
> this message came from the urgent message system
#### `HAS_THREAD`
`1 << 5`. Name provided by `@advaith#9121` (190916650143318016) in the Discord Developers server. Functionality not released yet.
#### `EPHEMERAL`
`1 << 6`. This message is only visible to the command-invoking user, and is dismissible by them.

[str]: https://docs.python.org/3/library/stdtypes.html#str
[int]: https://docs.python.org/3/library/stdtypes.html#int
[coro]: https://docs.python.org/3/library/asyncio-task.html#coroutine
[cmd]: #command
[grp]: #group
[set]: https://docs.python.org/3/library/stdtypes.html#set
[slash]: #slash
[on_ready]: https://discordpy.readthedocs.io/en/latest/api.html#discord.on_ready
[Bot]: https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Bot
[AppInfo]: https://discordpy.readthedocs.io/en/latest/api.html#discord.AppInfo
[appl_info]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.application_info
[opt]: #option
[opttype]: #applicationcommandoptiontype
[bool]: https://docs.python.org/3/library/stdtypes.html#bool
[member]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Member
[guild]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Guild
[channel]: https://discordpy.readthedocs.io/en/latest/api.html#discord.TextChannel
[role]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Role
[obj]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Object
[webhook]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Webhook
[flags]: https://discord.com/developers/docs/resources/channel#message-object-message-flags