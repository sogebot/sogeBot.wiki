## Install and Upgrade
### Installation
- as SogeBot is not released yet, you need to clone repository https://github.com/sogehige/SogeBot.git
- you need to configure authentications in **config.ini**, which contain several categories
    - [twitch]
       - username - you need to create twitch account for bot to use
       - password - you can get your oauth password here http://twitchapps.com/tmi/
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
- if you want to upgrade bot, you need to pull commits from repository, this command will save your config.ini and update bot

    git stash; git pull --rebase origin master; git stash apply

- if you want fresh bot installation, backup your config.ini and SogeBot.db and copy it to your new installation
- **don't forget to npm install after each update**