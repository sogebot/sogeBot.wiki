If you want to install and upgrade bot, check [Install and Upgrade](https://github.com/sogehige/SogeBot/wiki/Install-and-Upgrade) page

## Table of contents
- [Commercial](https://github.com/sogehige/SogeBot/wiki/Command-list#commercial)
- [Permissions](https://github.com/sogehige/SogeBot/wiki/Command-list#permissions)
- [Alias system](https://github.com/sogehige/SogeBot/wiki/Command-list#alias-system)
- [Custom commands system](https://github.com/sogehige/SogeBot/wiki/Command-list#custom-commands-system)
- [Cooldowns system](https://github.com/sogehige/SogeBot/wiki/Command-list#cooldowns-system)
- [Keywords system](https://github.com/sogehige/SogeBot/wiki/Command-list#keywords-system)
- [Moderation system](https://github.com/sogehige/SogeBot/wiki/Command-list#moderation-system)
- [Timers system](https://github.com/sogehige/SogeBot/wiki/Command-list#timers-system)
- [Points system](https://github.com/sogehige/SogeBot/wiki/Command-list#points-system)
- [Price system](https://github.com/sogehige/SogeBot/wiki/Command-list#price-system)
- [Songs system](https://github.com/sogehige/SogeBot/wiki/Command-list#songs-system)
- [Ranks system](https://github.com/sogehige/SogeBot/wiki/Command-list#ranks-system)
- [Raffle system](https://github.com/sogehige/SogeBot/wiki/Command-list#raffle-system)
- [Queue system](https://github.com/sogehige/SogeBot/wiki/Command-list#queue-system)
- [Highlights system](https://github.com/sogehige/SogeBot/wiki/Command-list#highlights-system)
- [Overlays](https://github.com/sogehige/SogeBot/wiki/Command-list#overlays)
- [Games](https://github.com/sogehige/SogeBot/wiki/Command-list#games)
- [Miscellaneous settings and commands](https://github.com/sogehige/SogeBot/wiki/Command-list#miscellaneous-settings-and-commands)

## Commercial
`!commercial [seconds]` - run a commercial, valid seconds arguments: 30, 60, 90, 120, 150, 180

## Permissions
Permissions can be set and changed for every command.
### Commands | OWNER
- !permission [viewer|mods|owner|disable] [command]
    - example: !permission viewer points set
    - **!points set** will be usable by any viewer

## Alias system
### Commands | OWNER
`!alias add owner|mod|regular|viewer !alias !command` - will create alias for specified command

`!alias edit owner|mod|regular|viewer !alias !command`

`!alias list` - bot will print list of created aliases

`!alias remove !alias` - remove alias

`!alias toggle !alias` - enable/disable specified alias

`!alias toggle-visibility !alias` - enable/disable **visibility** of specified alias

`!alias` - bot will print usage of !alias commands

## Custom commands system
### Commands | OWNER
`!command add owner|mod|regular|viewer !command <bot-response>` - will create command with specified response

`!command edit owner|mod|regular|viewer !command <bot-response>`

`!command list` - bot will print list of created commands

`!command remove !command`

`!command toggle !command` - enable/disable specified command

`!command toggle-visibility !command` - enable/disable **visibility** of specified command

`!command` - bot will print usage of !command commands

## Cooldowns system
`!cooldown <!command|keyword> <global|user> <seconds> <true|false>` - **OWNER** - set cooldown for command or keyword (per user or global), true/false sets whisper message, if you want to unset, set 0 seconds
 
`!cooldown toggle moderators <keyword|!command> <global|user>` - **OWNER** - enable/disable specified keyword or !command cooldown for moderators

`!cooldown toggle owners <keyword|!command> <global|user>` - **OWNER** - enable/disable specified keyword or !command cooldown for owners

`!cooldown toggle enabled <keyword|!command> <global|user>` - **OWNER** - enable/disable specified keyword or !command cooldown

## Keywords system
### Commands | OWNER
`!keyword add <keyword> <bot-response>` - will create keyword with specified response
> e.g !keyword add twitter You can check my twiter https://twitter.com/sogehige

> then response is triggered with twitter 

> "Do you have twitter?" -> bot will automatically response

`!keyword edit keyword <bot-response>`

`!keyword list` - bot will print list of created keywords

`!keyword remove <keyword>`

`!keyword toggle <keyword>` - enable/disable specified keyword

`!keyword` - bot will print usage of !keyword commands

## Moderation system
### Commands
`!permit <username> <count:optional:default:1>` - **MODS** - user will be able to post a <count> of link without timeout

### Settings
- !set moderationLinks true/false
    - default: true
    - will enable/disable links moderation
- !set moderationLinksTimeout [seconds]
    - default: 120
    - how long will be user timeouted for links
- !set moderationSymbols true/false
    - default: true
    - will enable/disable symbols moderation
- !set moderationSymbolsTimeout [seconds]
    - default: 120
    - how long will be user timeouted for symbols
- !set moderationSymbolsTriggerLength [number-of-chars]
    - default: 15
    - chat messages with same or more than [number-of-chars] will be moderated with symbols
- !set moderationSymbolsMaxConsecutively [number-of-chars]
    - default: 10
    - how many symbols can be sent consecutively
- !set moderationSymbolsMaxPercent [percent]
    - default: 50
    - how many percentage of symbols can be in chat message
- !set moderationLongMessage true/false
    - default: true
    - will enable/disable long message moderation
- !set moderationLongMessageTimeout [seconds]
    - default: 120
    - how long will be user timeouted for symbols
- !set moderationLongMessageTriggerLength [number-of-chars]
    - default: 300
    - chat messages with same or more than [number-of-chars] will be moderated as long message
- !set moderationCaps true/false
    - default: true
    - will enable/disable caps moderation
- !set moderationCapsTimeout [seconds]
    - default: 120
    - how long will be user timeouted for caps
- !set moderationCapsTriggerLength [number-of-chars]
    - default: 15
    - chat messages with same or more than [number-of-chars] will be moderated with caps
- !set moderationCapsMaxPercent [percent]
    - default: 50
    - how many percentage of caps can be in chat message
- !set moderationSpam true/false
    - default: true
    - will enable/disable spam moderation
- !set moderationSpamTimeout [seconds]
    - default: 120
    - how long will be user timeouted for spam
- !set moderationSpamTriggerLength [number-of-chars]
    - default: 15
    - chat messages with same or more than [number-of-chars] will be moderated with spam
- !set moderationSpamMaxLength [number-of-chars]
    - default: 15
    - how long spam messages can be expected (example: lorem ipsum lorem ipsum -> 'lorem ipsum' = 11 chars)
- !set moderationEmotes true/false
    - default: true
    - will enable/disable emotes moderation
- !set moderationEmotesTimeout [seconds]
    - default: 120
    - how long will be user timeouted for emotes
- !set moderationEmotesMaxCount [number-of-emotes]
    - default: 15
    - chat messages with same or more than [number-of-emotes] will be moderated with emotes
- !set moderationWarnings [number]
    - default: 0
    - will enable additional warnings before timeout
- !set moderationWarningsTimeouts true/false
    - default: true
    - will enable/disable timeouts warnings

## Timers system
Timers system will periodically print out set responses, when certain requirements are met.

### Commands | OWNER
`!timers set -name [name-of-timer] -messages [num-of-msgs-to-trigger|default:0] -seconds [trigger-every-x-seconds|default:60]` - will create or update timers with specified requirements to meet

`!timers unset -name [name-of-timer]` - remove timer and all responses

`!timers add -name [name-of-timer] -response '[response]'` - add response to specified timer

`!timers rm -id [id-of-response]` - remove response by id

`!timers list` - return list of timers

`!timers list -name [name-of-timer]` - return responses of specified timer

`!timers toggle -name [name-of-timer]` - enable/disable specified timer

`!timers toggle -id [id-of-response]` - enable/disable specified response

`!timers` - show timers system usage help


## Points system
### Commands | OWNER
- !points add [username] [number]
    - add [number] points to specified [username]
- !points remove [username] [number]
    - remove [number] points to specified [username]
- !points all [number]
    - add [number] points to all **online** users
- !points set [username] [number]
    - set [number] points to specified [username]
- !points get [username]
    - get points of [username]
- !makeitrain [number]
    - add maximum of [number] points to all **online** users

### Commands | VIEWER
- !points give [username] [number]
    - viewer can give his own [number] points to another [username]
- !points
    - print out points of user

### Settings
`!set pointsName <format|default:from_lang_file>`
  - format: singular|plural **OR** singular|x:multi|plural
  - example of x:multi usage:
    - Kredit|4:Kredity|Kreditu
    - 1 - Kredit
    - 2, 3, 4 - Kredity
    - 5<= - Kreditu 

`!set pointsResponse <response|default:from_lang_file>` - available variables to use in response: (amount), (pointsName), (username)

`!set pointsInterval <number|default:10>` - interval in minutes to give points when online

`!set pointsPerInterval <number|default:1>` - how many points to give per interval when online

`!set pointsIntervalOffline <number|default:30>` - interval in minutes to give points when offline

`!set pointsPerIntervalOffline <number|default:1>` - how many points to give per interval when offline

`!set pointsMessageInterval <number|default:5>` - how many messages until points are added

`!set pointsPerMessageInterval <number|default:1>` - how many points given per message interval

## Price system
### Note
Price system will work only when Points system is enabled! Price system will put command behind points paywall.

### Commands | OWNER
- !price set [command] [number]
    - will set price of command to [number] points
- !price list
    - bot will print list of created prices
- !price unset [command]
    - remove price of command
- !price
    - bot will print usage of !price commands

## Songs system
### Note
Song system will serve songrequest list and playlist on specified port in config.ini! Please set your username and password in config.ini for ytplayer as well!

### Commands | OWNER
- !skipsong
- !bansong or !bansong [video-id]
    - will ban current song or song specified by id and timeout user requested song
- !unbansong [video-id]
- !playlist add [video-id|youtube-url]
    - add song to playlist
- !playlist remove [video-id]
- !playlist steal
- !playlist 
    - bot will print usage of !price commands

### Commands | VIEWER
- !songrequest [video-id|youtube-url]
- !wrongsong
    - will cancel song requested by user
- !currentsong

### Settings
- !set songs_volume [number]
    - default: 25
    - will set global volume for all songs
- !set songs_duration [number]
    - default: 10
    - set maximum song length in minutes (only for songrequests)
- !set songs_shuffle true/false
    - default: false
    - if set on true, playlist will play in random order
- !set songs_playlist true/false
    - default: true
    - if set on true, playlist will play 
- !set songs_songrequest true/false
    - default: true
    - if set on true, songrequests will play

## Ranks system
### Commands | OWNER
- !rank add [hours] [rank]
- !rank list
- !rank remove [hours]
- !rank help

### Commands | VIEWER
- !rank

## Raffle system
### Commands
`!raffle pick` - **OWNER** - pick or repick a winner of raffle

`!raffle remove` - **OWNER** - remove raffle without winner

`!raffle open ![raffle-keyword] [-min #?] [-max #?] [-for followers,subscribers?]`
- open a new raffle with selected keyword,
- -min # - minimal of tickets to join, -max # - max of tickets to join -> ticket raffle
- -for followers,subscribers - who can join raffle, if empty -> everyone

`!set raffleAnnounceInterval [minutes]` - **OWNER** - reannounce raffle interval each x minutes

`!raffle` - **VIEWER** - gets an info about raffle

`![raffle-keyword]` *or* `![raffle-keyword] <tickets>` - **VIEWER** - join a raffle *or* ticket raffle with amount of tickets

## Queue system
| Command              | Default permission | Info                                           |
|----------------------|:------------------:|------------------------------------------------|
| !queue               | VIEWERS            | gets an info whether queue is opened or closed |
| !queue open          | OWNER              | open a queue                                   |
| !queue close         | OWNER              | close a queue                                  |
| !queue pick [amount] | OWNER              | pick [amount] \(optional) of users from queue  |
| !queue join          | VIEWERS            | join a queue                                   |
| !queue clear         | OWNER              | clear a queue                                  |

### Commands | VIEWER
- !raffle
    - gets an info about raffle
- ![raffle-keyword]
    - join a raffle

## Highlights system
`!highlight <optional-description>` - save highlight timestamp with optional-description

`!highlight list` - get list of highlights in current running or latest stream

## Overlays
`!alert type=<image|audio|video|text|clip|html> duration=<default:1000> time=<default:1000> delay=<default:0> position=<default:center> volume=<default:100> x-offset=<default:0> y-offset=<default:0> size=<default:not-set> filters=<default:not-set> class=<default:not-set> text=<default:not-set> id=<default:not-set> url=<default:not-set>`
  - type - image, audio, video, text, html
  - duration - how long should be fadeIn animation in ms (default: 1000)
  - time - when should disappear in ms (default: 1000)
  - delay - delay of show/play in ms (default: 0)
  - position - top (or top-center), top-left, top-right, left, center, right, bottom (or bottom-center), bottom-left, bottom-right (default: center)
  - volume - set audio/video volume 0-100 (default: 100) - clip is always muted
  - x-offset - move image or video horizontally
  - y-offset - move image or video vertically
  - size - change size of video (only) in pixels
  - filters(video) - grayscale, sepia, tint, washed
  - class - set css class of object
  - text(text) - need to be in simple quotation marks, example: `text='Lorem Ipsum'`
  - id - specify id of a clip
  - url - specify url of a clip or html page

`!alert` can be also chainable with more than one type

**Example:**
`!alert type=image url=https://vignette3.wikia.nocookie.net/nonciclopedia/images/c/c5/Nelson_Muntz.png/revision/latest?cb=20100615074911 duration=250 time=750 position=bottom-right | type=audio url=https://www.myinstants.com/media/sounds/the-simpsons-nelsons-haha.mp3`

## Games
### Bets system
#### Note
Bets system will work only when Points system is enabled!

#### Commands | MODS
- !bet open [-timeout 2] -title "Your bet title" option | option | option | ...
    - open a new bet with selected options
    - timeout before bet lock in minutes, optional, default: 2
    - title must be in `""`
- !bet close [index]                  
    - close a bet and select option as winner
- !bet refund                 
    - close a bet and refund all participants

#### Commands | VIEWERS
- !bet                                                  
    - gets an info about bet
- !bet [index] [amount]                                
    - bet [amount] of points on [index]

#### Settings
- !set betPercentGain [0-100]          
    - sets amount of gain per option
- !set betCloseTimer [minutes]         
    - amount of minutes when you can bet

### Gambling system
#### Commands
`!duel <points>` - **VIEWERS** - start or participate in duel

`!seppuku` - **VIEWERS** - will kick user from chat

`!roulette` - **VIEWERS** - 50% chance to kick user from chat

`!fightme <user>` - **VIEWERS** - user who lost will me kicked from a chat

#### Settings
`!set duelCooldown <seconds>` - global cooldown for !duel

`!set fightmeCooldown <seconds>` - global cooldown for !fightme

`!set gamblingCooldownBypass true/false` - bypass cooldown for mods/owner

## Miscellaneous settings and commands
`!merge from-user to-user` - will move old username to new username

`!followage <optional-username>` - how long is user following channel with optional username

`!age <optional-username>` - how old is users account 

`!set list` - bot will print out list of all configuration

`!set lang <language>` - will set language of your bot responses, currently available en, cs

`!uptime` - how long your stream is online

`!subs` - show online subs count, last sub and how long ago

`!followers` - show online followers count, last follow and how long ago

`!lastseen <username>` - when user send a message on your channel

`!watched <optional-username>` - how long user watching your stream with optional username

`!me` - shows points, rank, watched time of user and message count

`!top <time|points|messages>` - shows top 10 users ordered by [time|points|messages]

`!set disableSettingsWhispers true/false` - disable whisper notification on settings change

`!set disableWhisperListener true/false` - disable whisper command listening

`!set sendWitMe true/false` - use /me for bot responses