Customize a User Profile from the bot.

# Basic Commands

## User Info
`j/lvlinfo`

This command will show you your user info or a users info if there is username or id after the command.

## User Rank
`j/rank`

This command will show you a smaller rank card of you, or a user ID.

## Give a user a Rep point
`j/rep user`

Will give a user a rep point. You may give rep once every 12 hours.

Rep is the heart on the profile

## Profile
`j/profile`

This will show you your profile, or a userid you give.

***

# Customizing Your profile
The base command we will be using is `j/lvlset`

## Leveling Up Customizations
You can customize your level up image using the guide below.

The main commands we will be using is 

`j/lvlset levelup bg`

and 

`j/lvlset levelup color`

### bg flag
`j/lvlset levelup bg <image_name>`

<image_name> will be gotten from the command `j/backgrounds`.

**custom backgrounds will come soon**

### color flag
`j/lvlset levelup color info [color]`

[color] being `default`, `hex`, `white`

You may get hexcodes from this site: http://www.w3schools.com/colors/colors_picker.asp
The hex method will look like `j/lvlset levelup color info #6699ff`

## Profile Card Customizations
### Customizing Background
To customize your profile card background we will be using the methods below.

To get a list of premade backgrounds use `j/backgrounds`

`j/lvlset profile bg backgroundname`

You may use you own background by using the command below

`j/customcontent cbg custombg profile <url_here>`

<url_here> being a custom .jpg, or .png img url. Nothing more then 7.5MB in size. and must be greater then 300px 1:1 in size.

### Setting profile Colors
Base command 

`j/lvlset profile color <profile_section> <color>`


Valid Profile Sections: exp, badge, info, all

Progress Bar: exp, badge (badge is the color behind the progress bar.)
Info: The color where Rank, Level, Balance are at. Also the light shaded color behind the middle text.

## Profile Info and Title
`j/lvlset profile <text>`

Valid Text is: info, title

`j/lvlset profile info What ever you want here`

`j/lvlset profile title Your short title here`

***

## Leader Boards
You can check ranks and rep using the top.

`j/top`

To see rep use 

`j/top -rep`