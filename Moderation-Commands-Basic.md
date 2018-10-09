# This page will explain the moderation commands.
### These commands need the moderation role.

## Banning Members
Banning members is easy and simple yes, you can right click their name and click ban, but if you just want to ban them for a few days, this commands will help.

With the command `j/ban` you will be able to ban any member below the moderation role.

`j/ban <user> [days] [reason]`

If days is not a number, it's treated as the first word of the reason.
Minimum 0 days, maximum 7 days. Defaults to 0.

## Soft Ban Members
With the command below

`j/softban <user> [reason]`

You can `kick` a member, removing 1 days of messages.

**This will not ban them**

***

## Kicking members
If you want to kick a user, you can use the follow command
`j/kick <user>`

This will simply kick the member, if you want to have a reason for the kick, made into logs you can use

`j/kick <user> [reason]`

***

## Quick edit roles
If you want to edit role colors or role names, this will make it easier for you, if you are on mobile.

The main command being `j/editrole`

### Role Colors
You can use the sub commands `color` (`colour` is also accepted) or `name` to edit those values.

`j/editrole color <rolename> <value>`

Use double quotes if the role contains spaces.
Colors must be in hexadecimal format.

http://www.w3schools.com/colors/colors_picker.asp

Examples:

`j/editrole color "Server Owner" #ff0000`

`j/editrole color Test #ff9900`

### Role Names
`j/editrole name <role> <name>`

Edits a role's name

Use double quotes if the role or the name contain spaces.
Examples:
`j/editrole name "The Owner" Commander`

***

## Muting Members
You can mute members to stop them from, being annoying.

`j/mute <user> [reason]`

Defaults to channel if server flag not used

`j/mute server <user> [reason]` will server mute them.

## Unmute Members
You can unmute a member by using the command

`j/unmute <user>`

***

## Checking name changes
Want to see what other names/nicks a user used?

You can use the command

`j/names <user>`

`<user>` accepts `@name` - `"name#0293"` - `012345678901234`

***

## Rename Users
On a mobile device? Well you can simply rename a user on mobile, easy.
Use the command

`j/rename <user>`

You can rename the user easy.

***

## Sending a private message
### Requires Mod Role
You can send a message to user using this command `j/pm <user_name> Message here`

This will not say who sent the message.

[More commands](https://github.com/JoeKoen/Janice-Bot/wiki/Moderation-Commands-More)