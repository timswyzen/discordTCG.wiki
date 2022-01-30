The mechanics library is a set of functions that are used often in designing cards (or some other purposes). This is documentation on how to use it. Remember to `import mechanics` if you'd like to use these.

To note: Any mechanics that affect the match (like healing, nodes, etc) require `yield from` before them. 

## Functions

`mechanics.getPlyData( discordUser ply )`

Takes a *Discord* user object. Returns raw `library` of player data.

`mechanics.theHandout()`

Grants each player $100. Used mostly for testing.

`mechanics.sacNode( Player ply, Player enemy, int index )`

Sacrifices ply's node at index in the player's nodeList.

`mechanics.millCard( Player ply )`

Cleanly mills for the player.

`mechanics.activateNode( str nodeName, Player ply, Player opponent )`

Activates the per-turn ability of the given Node, under the control of ply. Node does not need to exist for the player.

`mechanics.discordUserToPlayerObj( str discordID )`

Takes the Discord ID of a user as input. Returns the Player object of that user, or `None` if they aren't playing.

`mechanics.playerObjToDiscordID( Player ply )`

Takes a game Player object, returns their Discord ID.

`mechanics.isGameRunning( TCGame match )`

Checks if this game exists. Returns `bool`

`mechanics.gameOver( str loserID )`

Ends a match. Takes the Discord ID of the loser only. 

`mechanics.grantCard( str discordID, str cardName, int amount )`

Grants amount of card cardName to a user given by their discordID.

`mechanics.getBal( str discordID )`

Returns `int` of player's money.

`mechanics.grantMoney( str discordID, int amt )`

Grants amt of the currency to the player by their Discord ID.

`mechanics.getPacks( str discordID )`

returns `int` of player's number of packs.

`mechanics.grantPacks( str discordID, int amt )`

Grants amt of packs to the player by their Discord ID.

`mechanics.damage( Player ply, int amt )`

Damages the player by amt, calling triggers and checking for death.

`mechanics.heal( Player ply, int amt )`

Heals the player by amt, calling triggers and checking for death.

`mechanics.add_to_trigger_queue( str trigger, Player ply, any data )`

trigger field should be "HEAL", "DAMAGE", "BURN", "MILL", "SAC", "NODESPAWN", or "PLAYED_CARD" depending on what you want to spoof the trigger of. dataPassed is the heal/damage amount, list of burned cards, milled card, sacrificed node, spawned node, or the played card (all their names as strings).
playerObj is the player who was affected. ONLY the opponent player's nodes will trigger.