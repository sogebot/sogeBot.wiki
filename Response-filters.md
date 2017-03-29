Response filters are usable in notices, custom commands, keywords

## Global variables
`(sender)` - returns username of viewer, who triggered this message

## Random filters
`(random.online.viewer)` - returns random online viewer

`(random.online.follower)` - returns random online follower

`(random.online.subscriber)` - returns random online subscriber

`(random.viewer)` - returns random viewer (offline included)

`(random.follower)` - returns random follower (offline included)

`(random.subscriber)` - returns random subscriber (offline included)

`(random.number-#-to-#)` - returns random number from # to # - example: `(random.number-5-to-10)`

`(random.true-or-false)` - returns randomly true/false

## Custom variables
**\#** is name of variable, e.g. mmr as `(get.mmr)`

`(get.#)` - will return value of specified variable

`(set.#)` - will set value for specified variable 
  - **example:**
    - _command:_ `!mmr`
    - _response:_ `(set.mmr)`
    - _chat:_ `!mmr 1000`
    - _response_: `no response` - bot will silently set mmr variable to 1000

`(var.#)` - will set value for specified variable **if** argument is passed, else will return its value
  - **IS USABLE ONLY WITH CUSTOM COMMANDS**
  - **example:**
    - _command:_ `!mmr`
    - _response:_ `My MMR value is (var.mmr)`
    - _chat:_ `!mmr 1000`
    - _response_: `no response` - bot will silently set mmr variable to 1000
    - _chat:_ `!mmr`
    - _response_: `My MMR value is 1000`

`(param)` - is temporary variable
  - **example:**
    - _command:_ `!say`
    - _response:_ `(sender) said: (param)`
    - _chat:_ `!say Awesome!`
    - _response_: `foobar said: Awesome!`
 