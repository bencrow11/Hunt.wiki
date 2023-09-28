# Default Language Config

```
{
  "title": "Hunt",
  "fillerMaterial": "minecraft:white_stained_glass_pane",
  "reloadMessage": "§aReloaded Configs!",
  "captureHuntBroadcast": "§5[Hunt] §e{player} §ahas successfully hunted §e{pokemon}",
  "payMessage": "§5[Hunt] §eYou were paid {price} from hunt!",
  "endedHuntMessage": "§5[Hunt] §3The hunt for {pokemon} has ended!",
  "newHuntMessage": "§5[Hunt] §bThe hunt for {pokemon} has begun!"
}
```

# Language Values
- ``title`` - The title that is shown at the top of the Hunt menu.
- ``fillerMaterial`` - The material used as a border in the menu.
- ``reloadMessage`` - The message sent to sender of the reload command.
- ``captureHuntBroadcast`` - The message broadcasted to players when a Hunt is completed.
- ``payMessage`` - The message sent to a player that completes a hunt.
- ``endedHuntMessage`` - The message broadcasted when a hunt has expired.
- ``newHuntMessage`` - The message broadcasted when a new hunt has begun.

# Placeholders
The following placeholders are available:

- ``{player}`` - The player who completed the hunt.
- ``{pokemon}`` - The Pokemon being hunted.
- ``{price}`` - The reward value of the hunt.