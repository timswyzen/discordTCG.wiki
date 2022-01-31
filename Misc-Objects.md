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

`node.energy`

`int` - energy cost of the Node

`node.funcs`

`List[NodeFunction]` - A list of functions that the Node has. For example:

```
async def damage_func(ply, enemy, dataPassed, affectedPlayer):
    # dataPassed is damage dealt
    if affectedPlayer == "enemy":
        await mechanics.heal(ply, dataPassed)
    else:
        return False


FUNC_LIST = [
    NodeFunction(
        func=damage_func,
        trigger_type="DAMAGE"
    )
]

addNode(NAME, DESC, ENERGY, FUNC_LIST)
```

Possible triggers: "HEAL", "DAMAGE", "BURN", "MILL", "SAC", "NODESPAWN", "PLAYED_CARD", "TURN_START", "ETB", "LTB"

"ETB" and "LTB" are handled in separate functions than any other triggers; they do not get passed any data.

If there's a condition in the trigger function (e.g., only trigger for the opponent), make sure to `return False` if the condition is not met.