##Base Structure of a Plugin File.

```
var discord = require('discord.js-router');

//These will always Trigger no matter what.
discord.on('ready', function() {});
discord.on('disconnected', function() {});

//This will only Trigger once a Message has been Processed & Contained your Trigger Word 'pw!'
discord.on('cmd', function(cmd, args, message) {});

//This will only be sent if you enabled `reactions` in your options to true.
discord.on('messageReactionAdd', function(reaction, user) {});
discord.on('messageReactionRemove', function(reaction, user) {});

//This will only be sent if you enabled `members` in your options to true.
discord.on('guildMemberRemove', function(member) {});
discord.on('guildMemberAdd', function(member) {});

//This will only be sent if you enabled `guilds` in your options to true.
discord.on('guildCreate', function(guild) {});
discord.on('guildDelete', function(guild) {});
```