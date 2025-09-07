# PearlBotV1
A pearlbot made for 2b2t.org. You can set pearls and load it via in game chat, it has a livechat to discord, it contains autodisconnect and autoreconnect, it can automaticly send advertisements in chat, it has a home location where it will chill and more!


A minecraft bot that is connected to discord that can load your pearls!

To setup download the files, install all packets and fill in the info from config.json.
To add your account to it fill in something like your username next to username in the botOptions in the main.js file on line 44.
When you start the bot  with node main.js it will ask yout to login in the console with your microsoft account and then it will be added! To change to a other account just change the username again in the botOption.

To load your pearls just dm /w [BotMcUsername] load/load_backup to load your pearl

To set a pearl and/or backup pearl you run the commands:
!add_main [username] [x, y, z]
or
!add_backup [username] [x, y, z]

and to remove them again:
!remove_main [username]
or
!remove_backup [username]

DO NOT FORGET:
To set a pearl, place a button on around eye height and use the coordinates from the air block directly under the STONE button. It needs to be able to stand there as it walks to directly that block and it then hits the nearest STONE button. (you can change the thing it interacts with in the code)

Complete feature list:
Set home coords for the bot where it will stay when afk
List and remove pearls
Add main and backup pearls for unlimitid accounts
Load your main and backup pearls
Auto disconnect that you can enable/disable via discord commands
AnitAfk
Autoeat (may be glitchy so set a bed!!!)
Send specific messages in chat with a set delay + some random delay (add the messages in ads.txt) (!startads to start it)
Livechat to discord
Visual range message to discord
!connect to connect the bot as it wont connect automaticly
!stop to terminate the entire system
!home to let the bot walk to its home when it glitched
Auto offhand for totems


WARNING!!!!!!!!!
It may does not reconnect after a kick.
Auto eat can be glitchy so set a bed incase it dies.
It could miss the button so just so you know!
