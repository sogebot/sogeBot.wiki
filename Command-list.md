If you want to install and upgrade bot, check [Install and Upgrade](https://github.com/sogehige/SogeBot/wiki/Install-and-Upgrade) page

## Table of contents
- [Alias system](https://github.com/sogehige/SogeBot/wiki/Command-list#alias-system)
- [Custom commands system](https://github.com/sogehige/SogeBot/wiki/Command-list#custom-commands-system)
- [Keywords system](https://github.com/sogehige/SogeBot/wiki/Command-list#keywords-system)
- [Moderation system](https://github.com/sogehige/SogeBot/wiki/Command-list#moderation-system)
- [Notice system](https://github.com/sogehige/SogeBot/wiki/Command-list#notice-system)

## Notes
Currently, there isn't possible to change permissions of commands.

## Alias system
### Commands | OWNER
- !alias add [command] [alias] 
    - will create alias for specified command
    - e.g !alias add points exp - !exp will trigger !points command
- !alias list 
    - bot will print list of created aliases
- !alias remove [alias] 
- !alias 
    - bot will print usage of !alias commands

## Custom commands system
### Note
Currently, custom commands are used as trigger to post message as bot. Advanced custom commands will be available in future.
### Commands | OWNER
- !command add [command] [bot-response]
    - will create command with specified response
    - e.g !command add twitter You can check my twiter https://twitter.com/sogehige
    - then response is triggered with !twitter
- !command list
    - bot will print list of created commands
- !command remove [command]
- !command
    - bot will print usage of !command commands

## Keywords system
### Commands | OWNER
- !keyword add [keyword] [bot-response]
    - will create keyword with specified response
    - e.g !keyword add twitter You can check my twiter https://twitter.com/sogehige
    - then response is triggered with twitter 
    - "Do you have twitter?" -> bot will automatically response
- !keyword list
    - bot will print list of created keywords
- !keyword remove [keyword]
- !keyword
    - bot will print usage of !keyword commands

## Moderation system
### Commands | OWNER
- !permit [username]
    - user will be able to post a **ONE** link without timeout

### Settings
- !set moderationLinks true/false
    - default: true
    - will enable/disable links moderation
- !set moderationSymbols true/false
    - default: true
    - will enable/disable symbols moderation
- !set moderationLongMessage true/false
    - default: true
    - will enable/disable long message moderation
- !set moderationCaps true/false
    - default: true
    - will enable/disable caps moderation
- !set moderationSpam true/false
    - default: true
    - will enable/disable spam moderation

## Notice system
Notice system will periodically print out notices, when certain requirements are met.

### Commands | OWNER
- !notice add [text]
- !notice list
    - bot will print list of created notices
- !notice get [notice-id]
    - will print selected notice
- !notice remove [notice-id]
- !notice
    - bot will print usage of !notice commands

### Settings
- !set noticeInterval [number]
    - default: 10
    - minimal amount of minutes to print notice
- !set noticeMsgReq [number]
    - default: 10
    - minimal amount of messages in chat to print notice