## Install and Upgrade
### Installation
    - [twitch]
       - username - you need to create twitch account for bot to use
       - password - you can get your oauth password here http://oauth.sogehige.tv/
       - owners - bot owners, e.g. someone1 or someone1, someone2
       - clientId - you can use specified clientId by default, or you can create you own application on twitch and use your own clientId
       - color - set bot color in a chat, hex colors must be escaped \#191970
    - [panel]
       - username - your login username to ytplayer
       - password - your login password to ytplayer
       - port - port, where webpanel will be served
       - domain - where is your bot served
       - token - use default or change it to some random hash for more safety 
    - [systems] - you are able to enable/disable bot systems, this needs a bot restart
- if you want to use `!title` and `!game` you need to add bot as channel editor in http://twitch.tv/yourusername/dashboard/permissions 
- before starting a bot, you need to install npm dependencies

    `npm install`

- check [release page](https://github.com/sogehige/SogeBot/releases/latest) if you need to run `npm migrate`
- start bot

    `npm start`

- To access webpanel, go to `http://localhost:<port>` where port is configured in config.ini (default: 20000)

### Upgrade
- Backup your config.ini and SogeBot.db
- unzip new sogeBot version
- copy your backup files to a bot directory
- run **npm install** and you're ready!