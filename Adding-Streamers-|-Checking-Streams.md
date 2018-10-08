# Checking or Adding automated messages for streamers


# Getting Started
If you want to add a Twitch channel alerts we will need a client id.
You can get your Twitch Token By doing the steps below

Follow these steps:
  1. Go to this page: https://dev.twitch.tv/dashboard/apps.
  2. Click 'Register Your Application'
  3. Enter a name, set the OAuth Redirect URI to 'http://localhost', and
     select an Application Category of your choosing.
  4. Click 'Register', and on the following page, copy the Client ID.

One you do those steps, and have your Client ID
You may the command

`j/streamset twitchtoken <token>`

`<token>` being your copied ID.


## Check for Streamers online
### Hitbox
`j/hitbox <stream>`

### Mixer
`j/mixer <stream>`

### Picarto 
`j/picarto <stream>`

### Twitch
`j/twitch <stream>`

### YouTube
Coming soon

## Add Stream Alerts
`j/streamalert <platform> <username>`

Valid Platforms: hitbox, mixer, picarto, twitch

**To remove a notification alert run the same command again like when you added them**

To stop **all** alerts `j/streamalert stop` will stop all alerts.

If you want the word to be spread when a user is a live, you may use the command below

`j/streamset mention <mention_type>`

Valid Mention Types: everyone, here, none

### Alert Autodelete
If you want the message to auto delete, you can use the command below

`j/streamset autodelete`

Will toggle on/off of auto delete, on by default.