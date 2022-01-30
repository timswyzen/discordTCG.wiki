# Card object

## Variables

`card.name`

`str` - name of the card

`card.cost`

`int` - cost of the card

`card.rarity`

`char` - C (common), U (uncommon), R (rare), S (uncollectable/special)

`card.func`

`function` - the function that activates when the card is played.

`card.targets`

`str` - the type of targets the card asks for. "FRIENDLY_NODE", "PLAYER", or "ENEMY_NODE" (for now)

`card.desc`

`str` - Card's English written description

`card.cardtype`

`str` - Only functionally different type is "NodeGen"; NodeGens can only be played once per turn

# Node object

## Variables

`node.name`, `node.desc`

Name and description of the node

`node.func`

`function` - the function that occurs at the start of a player's turn if they control the Node

`node.spawnFunc`

`function` - the function that occurs when the Node is spawned

`node.energy`

`int` - energy cost of the Node

`node.deathFunc`

`function` - the function that occurs when the Node is sacrificed or destroyed

`node.triggerType`

`str` - when the Node's triggered function is triggered. 

Possible triggers: "HEAL", "DAMAGE", "BURN", "MILL", "SAC", "NODESPAWN", "PLAYED_CARD"

`node.triggerFunc`

`function` - the function that occurs when the Node is triggered.

If there's a condition in the trigger function (e.g., only trigger for the opponent), make sure to `return False` if the condition is not met.