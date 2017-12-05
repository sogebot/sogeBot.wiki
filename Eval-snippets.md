These `eval` snippets are working with custom commands responses

#### Available eval variables
**is**: *5.9.0* sender informations - is.subscriber, is.follower, is.mod, is.online

**random**: *5.9.0* same values as random filter - random.viewer, random.online.viewer....if no user is selected -> null

**sender**: current user who evoked eval

**param**: param of command

### 8ball game
**command:** `!8ball`

**response:** `$sender asks '(param)' - (eval var sayings = ['Signs point to yes.', 'Yes.', 'Reply hazy, try again.', 'My sources say no.', 'You may rely on it.', 'Concentrate and ask again.', 'Outlook not so good.', 'It is decidedly so.', 'Better not tell you now.', 'Very doubtful.', 'Yes - definitely.', 'It is certain.', 'Cannot predict now.', 'Most likely.', 'Ask again later.', 'My reply is no.', 'Outlook good.', "Don't count on it."]; return sayings[Math.floor(Math.random() * sayings.length)];)`

### Multitwitch url generator
**command:** `!multi`

**response:** `(eval if (param.length === 0) return ''; else return 'http://multitwitch.tv/' + param.replace(/ /g, '/');)`

### Love command
!commands add !love There is a $(customapi http://2g.be/twitch/randomnumber.php?=defstart=1&defend=100)% chance of love between $(user) and $(touser)

**command:** `!love`
**response:** `(api|http://2g.be/twitch/randomnumber.php?=defstart=1&defend=100) There is a (api._response)% change of love between $sender and $param