#### Syntax
* `<>` _Required_
* `[]` _Optional_
* `<]` _Required/Optional depending on prior argument provided_
* In most cases, the order you enter the command arguments isn't important.

## Access
#### Description
This toggles the public state of your horse. A public horse can be accessed by any player.
#### Usage
`/horses access`    
#### Alias
`a`

## Action
#### Description
This makes the horse you have selected perform a specific action.
#### Usage
`/horses action <action>`
#### Arguments
* `<action>` _The action you want the horse to do._
#### Available actions
* `bow` _Makes the horse bow its head._
* `rear` _Makes the horse rear._
* `open_mouth` _Makes the horse open its mouth._
* `call` _Makes the horse come to you, if you and the horse share a good relationship._
* `follow` _Makes the horse follow you to your right, if you and the horse share a good relationship._

## Addons
#### Description
This opens up a GUI inventory where you can access any special addons you horse might have. I.e. Forms.
#### Usage
`/horses addons`
#### Alias
`addon`

## Auction
#### Description
This puts your horse on the Market at a given starting bid and buy it now price with a specified bid increment.
#### Usage
`/horses auction <starting price> <bid increment> <buy it now price>`
#### Arguments
* `<starting price>` _The price the auction bids should start at._
* `<bid increment>` _How much the bid should increase by when a bid is placed._
* `<buy it now price>` _How much the horse can be bought for, without bidding._

## Award
#### Description
View your selected horse's awards, or give an award to a horse.
#### Usage
`/horses award [award] [c:color] [e:earnings]`
#### Arguments
* `[award]` _The name of the award (128 maximum character limit)._
* `[c:color]` _The color of the award._
* `[e:earnings]` _How much was earned by winning this award._
#### Colors
* `black, red, dark_green, brown, dark_blue, purple, cyan, gray, dark_gray, pink, green, yellow, blue, magenta, orange, white`

## Barnname
#### Description
Changes the barn-name of the horse you have selected.
#### Usage
`/horses barnname <name>`
#### Alias
`bn`
#### Arguments
* `name` _The desired barnname of the horse. (16 maximum character limit, alphanumeric characters only).

## Cart
#### Description
Mounts a cart to the horse(s) you have leashed.
#### Usage
`/horses cart`

## Claim
#### Description
Claims the horse you are sitting on. You cannot claim horses belonging to other players, or that are not within your rank limits.
#### Usage
`/horses claim`
#### Alias
`c`

## DnaChest
#### Description
Opens yours or another player's DNA Ender Freezer. (Similar to an ender chest).
#### Usage
`/horses dnachest [p:player]`
#### Alias
`dc`
#### Arguments
* `[p:player]` _The IGN of the player who's DNA Ender Freezer you wish to access.

## Global
#### Description
Add, Remove or View members added to all of your horses or specific groups.
#### Usage
`/horses global <add|remove|list> <u:player|g:group] [g:group(s)]`
#### Arguments
* `<add|remove|list>` _Add, Remove or view players who have access to your global list._
* `<p:player|g:group]` _Specify the player to add/remove OR specify the group to view when viewing list._
* `[g:group(s)]` _Specify what group(s) the player should be added/removed to/from._

## Help
#### Description
Displays all the commands the player has access to, with basic information on how to use them.
#### Usage
`/horses help [command|page]`
#### Alias
`h`
#### Arguments
* `[command|page]` _Get detailed help on a specific command, or view a different page of help commands._

## Home
#### Description
Sends the horse you have selected home. Can also send all of your horses home. If you send all home and specify a group, it will send home all the horses in that group.
#### Usage
`/horses home [all|check] [h:<stall|pasture>] [g:group]`
#### Arguments
* `[all|check]` _`all`: Specify if you want to send all of your horses home by adding 'all' to the arguments. `check`: Checks the location you are standing at for suitability to be a home._
* `[h:<stall|pasture>]` _Specify whether to send them to the 'stall' home or 'pasture' home. Stall is the default option. If a horse does not a set home at the specified home, it will not be moved._
* `[g:group]` _If specified, only horses within the specified group will be moved._

## Identifier
#### Description
Set or remove your horses group or prefix. Once a prefix has been set, it cannot be removed/changed.
#### Usage
`/horses identifier <set|remove> <group|prefix> [value]`
#### Arguments
* `<set|remove>` _Specify whether you want to `set`/`remove` the value._
* `<group|prefix>` _Specify whether you want to modify the `group` or `prefix`._
* `[value]` _The value you want to set the `group`/`prefix` to._

## Info
#### Description
Displays information about the horse you have selected. Displays specific information if a category is provided.
#### Usage
`/horses info <evaluation|page] [c:category]`
#### Alias
`i`
#### Arguments
* `<evaluation|page]` _Either get an evaluation of the horse, or specify page of information to be viewed._
* `[c:category]` _The category of information to be viewed. If no category is specified, then all information will be viewed._
#### Categories
* `basic` _Basic information about the selected horse._
* `attributes` _Attributes about the horse, i.e. Speed and Jump._
* `stats` _Statistics about the horse, i.e. Happiness, Hunger and Thirst._
* `medical` _Medical information about the horse._
* `misc` _Misc information about the horse._

## Item
#### Description
Opens the custom items spawn inventory. Allows the player to spawn in a max stack of any of the custom items provided by the plugin.
#### Usage
`/horses item`

## Lineage
#### Description
Gets a history of the selected horse's lineage. Retrieves up to 'great' relatives. Requires the selected horse to be registered.
#### Usage
`/horses lineage`

## List
#### Description
Lists the horses you or another player owns. If any sorting arguments are defined, then the list will be sorted based on those arguments.
#### Usage
`/horses list [page] [u:player] [g:group] [s:<injured|ill|invulnerable|original|pregnant>] [d:discipline] [p:prefix]`
#### Alias
`l`
#### Arguments
* `[page]` _The page of lists to be viewed._
* `[u:player]` _If specified, the player who's list you want to view._
* `[s:<injured|ill|invulnerable|original|pregnant>]` _The type of sorting you wish to be applied to the list._
* `[d:discipline]` _The discipline sorting you wish to be applied to the list._
* `[p:prefix]` _The prefix sorting you wish to be applied to the list._

## Lunge
#### Description
Lunges the horse you have leashed.
#### Usage
`/horses lunge`

## Market
#### Description
Access the Item and Horse market. Players are able to purchase supplies for their horses via the Item market, and can place bids/buy horses/manage their offers on the Horse market.
#### Usage
`/horses market`

## Member
#### Description
Add, Remove or View members added to the horse you have selected.
#### Usage
`/horses member <add|remove|list> <u:player|page]`
#### Alias
`members, m`
#### Arguments
* `<add|remove|list>` _Specify whether you want to add/remove a player, or view the list of added players._
* `<u:player|page]` _The player you want to add/remove OR the page you want to view._

## Name
#### Description
Changes the display name of the horse you have selected. This does not update the registry if the horse is registered.
#### Usage
`/horses name <name>`
#### Alias
`n`
#### Arguments
* `<name>` _The new name you want the horse to have. Supports colors with '&'.

## Notification
#### Description
Displays all the notifications you have or clears them.
#### Usage
`/horses notification <clear|page]`
#### Alias
`notif, notifications`
#### Arguments
* `<clear|page]` _Clears all your notifications or selects the page of notifications to be viewed._

## Player
#### Description
Displays information about a player. Don't specify a player to view information about yourself.
#### Usage
`/horses player [u:player] [page|option] [modifier] [value]`
#### Alias
`p`
#### Arguments
* `[u:player]` _The player who you wish to show information about._
* `[page|option]` _Gets the page of information to be viewed, or the option to be modified._
* `[modifier]` _Gets the modifier to be changed if an option was specified on the previous argument._
* `[value]` _The value to be changed if an option was specified in the previous argument._
#### Options
* `add` _Adds a value about the player._
* `get` _Gets a value about the player._
* `set` _Sets a value about the player._
* `rankup` _Ranks the player up._
* `rankdown` _Ranks the player down._
#### Modifiers
* `experience` _Changes the experience of the player._
* `group` _Changes the LevelTier (Group) of the player._
* `showname` _Changes/sets the ShowName of the player._
#### Values
* `group`
   * Default values: `newcomer, stablehand, trainee, advanced, master, champion, instructor, elite`
* `showname`
   * Default values:
       * `default` _Generates a normal style name.
       * `harrypotter` _Generates a Harry Potter style name.
       * `sso` _Generates an SSO-esque style name.
       * `female` _Sets the name gender as female._
       * `male` _Sets the name gender as male._

## Register
#### Description
Registers the horse you have selected with the name you specify. If your horse has already been registered, it will update any changes made to your horse. Your horse must be registered in order to breed!
#### Usage
`/horses register <name|update>`
#### Arguments
* `<name|update>` _The name you wish to register the horse with, or update the existing entry with (128 maximum character limit) OR update the existing registry entry with the latest information of the horse._

## Registry
#### Description
Accesses the horse registry. Search for a registered horse via its registered name.
#### Usage
`/horses registry <search|recover> <name|uuid>`
#### Arguments
* `<search|recover>` _Searches the registry for a horse OR recovers a deceased horse from the registry._
* `<name|uuid>` _The name/id of the horse you wish to search for/recover._

## Release
#### Description
Releases the horse you have selected. You must run the command again to confirm your decision.
#### Usage
`/horses release`

## Reload
#### Description
Reloads the plugin without reloading the server.
#### Usage
`/horses reload`

## Select
#### Description
Select the horse you riding, or select a horse by its barnname, or select another player's horse if you have access to it.
#### Usage
`/horses select [u:player] [barnname]`
#### Alias
`s, sel`
#### Arguments
* `[u:player]` _Specify a player if you want to select another player's horse._
* `[barnname]` _Specify the barnname of the horse you want to select._

## SetHome
#### Description
Sets a home for your horse.
#### Usage
`/horses sethome [h:<stall|pasture>]`
#### Arguments
* `[h:<stall|pasture>]` _Specify which home to set. If this is left empty, then it will default to the Stall home._

## Teleport
#### Description
Teleports your horse to you, or you to your selected horse. Can also teleport all your horses to you. If you teleport all and specify a group, it will teleport all the horses in that group to you.
#### Usage
`/horses teleport <to|here|(all [g:group])>`
#### Alias
`tp`
#### Arguments
* `<to|here|(all [g:group])>` _Specify whether to teleport the horse you have selected to you, or you to the horse you have selected OR teleport all your horses, or all your horses within a specific group._

## Transfer
#### Description
Sends a transfer request to transfer your selected horse to another player
#### Usage
`/horses transfer <u:player|accept|decline|cancel>`
#### Arguments
* `<u:player|accept|decline|cancel>` _Transfer the horse you have selected to a player, accept or decline a request or cancel a request._

## Version
#### Description
Gets the version of the plugin that is currently being run.
#### Usage
`/horses version`
#### Alias
`v`

## Vet
#### Description
Allows various veterinary practices to be performed on the selected horse.
#### Usage
`/horses vet <euthanize|examine|pregnancy> [value]`
#### Arguments
* `<euthanize|examine|pregnancy>` _Whether you want to euthanize (requires confirmation) the horse, examine the horse, or perform veterinary options about pregnancy._
* `[value]` _The value you want to examine/modify._
#### Values
##### Examine
* `general` _A general check-up._
* `genetics` _Examines the horse's genetics to get the genotype of it's coat._
* `injury` _Identifies any unknown injuries the horse may have._
* `illness` _Identifies any unknown illnesses the horse may have._
* `pregnancy` _Examines the overall health of the pregnancy, and the expected coat of the foal(s)._
##### Pregnancy
* `abort` _Aborts the pregnancy if the horse is pregnant._