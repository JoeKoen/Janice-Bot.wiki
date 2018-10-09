# Moderation Commands

To set a log channel, Users with the Admin Role for the bot must use `j/bmodset channel` in the desired reporting channel/warn logs channel.

***

# Warning System
### The follow set of commands will need the Moderation Role

Note: Valid usernames: @, UID, ID --- (UID: "name#000" in quotes | ID: 0000000000000)

## Send a Simple Warning.
Want to simply warn the user, well you can use the following command below

`j/warn [simple|1] <username> [Reason]`

## Kick them with a reason why
Simply kick the user and tell them why. They wont know who sent the message.

`j/warn [kick|2] <username> [Reason]`

## Soft Ban
This will kick them and erase up to 7 days of messages (to delete more you'll have to manually delete them server by using the Right Click feature.)

`j/warn [softban|3] <username> [reason]`

## Ban
Ban the user and tell them why.

`j/warn [ban|4] <user> <reason>`

***

# Warning Logs

## Check Warns
You can check your warns by using the command
`j/bcheck`

## Moderation check warns
You can check user warns by using the command
`j/bcheck <username>`

**You'll be able to check warns easier on the webserver for it soon**

## Editing / Removing Warns
You can edit cases (warns) by using the command below.

To edit a case: `j/case edit <case_number> <user> <reason>`

To remove a case: `j/case delete <case_number> <user>`

The <case_number> is found on the mod [bcheck](#moderation-check-warns)

***

# Reporting

## Reporting Users
You can report users by using the command below

`j/report <username> [reason]`

You can attach a image onto the report by uploading the image to the report, or adding the image link from discord by right clicking the image and click copy link, the image link must be the first thing in reason.

***

