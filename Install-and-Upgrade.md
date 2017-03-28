## Install and Upgrade
### Installation
    - [twitch]
       - username - you need to create twitch account for bot to use
       - password - you can get your oauth password here http://oauth.sogehige.tv/
       - owner - your twitch account, bot can be customized only with this account
       - color - your bot color in chat
       - clientId - you can use specified clientId by default, or you can create you own application on twitch and use your own clientId
    - [panel]
       - username - your login username to ytplayer
       - password - your login password to ytplayer
       - port - port, where webpanel will be served 
    - [systems] - you are able to enable/disable bot systems, this needs a bot restart
- before starting a bot, you need to install npm dependencies

    npm install

- start bot

    npm start

### Upgrade
- Backup your config.ini and SogeBot.db
- unzip new sogeBot version
- copy your backup files to a bot directory
- run **npm install** and you're ready!