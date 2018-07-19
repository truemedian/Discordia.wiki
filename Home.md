**Discordia** is an asynchronous Discord API library written in Lua for the Luvit runtime. Here, you can find tutorials and API references for the library. You can find more general information about Discordia in the repository's [readme](https://github.com/SinisterRectus/Discordia/blob/master/README.md) and more general information about Luvit at https://luvit.io/.

Reading the documentation here should answer most of your questions. If you are still having trouble, visit our [Discord channel](https://discord.gg/0SBTUU1wZTWVpm07).

**Note:** With the recent release of Discordia 2.0, this documentation is being mostly re-written. Please have patience while we continue to fix, update, and expand what is provided here.

## Discord Documentation

Discord has its own official API [documentation](https://discordapp.com/developers/docs/intro). Reading this is recommended, as it may supplement the Discordia documentation found here.

## Tutorials

### Beginner
- [[Setting up a Discord Application]]
- [[Installing Discordia]]
- [[Writing Your First Bot]]

### Experienced
- [[Asynchronous Programming]] - TODO
- [[Executing Lua with your bot]]

## Topics
- [[Classes]]
- [[Client options]]
- [[Containers and Iterables]]
- [[Discordia module]]
- [[Enumerations]]
- [[Errors and logging]]
- [[Events]]
- [[Extensions]]
- [[Input Resolution]] - TODO
- [[Managing Messages]]
- [[Managing Permissions]] - TODO
- [[Sharding]] - TODO
- [[Voice]] - TODO

## Class API

The following is a list of all classes with which users can expect to interact. Don't forget to read the documentation for parent classes! For example, some properties or methods for `GuildTextChannel` may be defined and documented in the `TextChannel` class.

Client
- [[Client]]

Utilities
- [[Clock]]
- [[Color]]
- [[Date]]
- [[Deque]]
- [[Emitter]]
- [[Logger]]
- [[Mutex]]
- [[Permissions]]
- [[Stopwatch]]
- [[Time]]

Abstract Containers
- [[Channel]]
- [[Container]]
- [[GuildChannel]]
- [[Snowflake]]
- [[TextChannel]]
- [[UserPresence]]

Containers
- [[AuditLogEntry]]
- [[Ban]]
- [[Emoji]]
- [[GroupChannel]]
- [[Guild]]
- [[GuildCategoryChannel]]
- [[GuildTextChannel]]
- [[GuildVoiceChannel]]
- [[Invite]]
- [[Member]]
- [[Message]]
- [[PermissionOverwrite]]
- [[PrivateChannel]]
- [[Reaction]]
- [[Relationship]]
- [[Role]]
- [[User]]
- [[Webhook]]

Abstract Iterables
- [[Iterable]]

Iterables
- [[ArrayIterable]]
- [[Cache]]
- [[FilteredIterable]]
- [[SecondaryCache]]
- [[WeakCache]]
