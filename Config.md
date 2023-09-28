# Default Config

```
{
  "sendHuntEndMessage": true,
  "sendHuntBeginMessage": true,
  "huntDuration": 60,
  "huntAmount": 7,
  "commonPokemonRarity": 7.0,
  "uncommonPokemonRarity": 4.0,
  "rarePokemonRarity": 1.0,
  "commonPokemonPrice": 100.0,
  "uncommonPokemonPrice": 500.0,
  "rarePokemonPrice": 700.0,
  "ultraRarePokemonPrice": 1000.0,
  "matchProperties": {
    "ability": true,
    "gender": true,
    "nature": true,
    "shiny": false
  },
  "customPrices": [
    {
      "species": "magikarp",
      "form": "",
      "price": 500.0
    }
  ]
}
```

# Config Settings

- **sendHuntEndMessage** - ``boolean`` - Should a broadcast be sent when a hunt expires?
- **sendHuntBeginMessage** - ``boolean`` - Should a broadcast be sent when a hunt starts?
- **huntDuration** - ``int`` - The duration, in minutes that a hunt should last.
- **huntAmount** - ``int`` - The amount of hunts happening at once.
- **commonPokemonRarity** - ``float`` - The minimum rarity value that a Pokemon should have to be classed as common.
- **uncommonPokemonRarity** - ``float`` - The minimum rarity value that a Pokemon should have to be classed as uncommon.
- **rarePokemonRarity** - ``float`` - The minimum rarity value that a Pokemon should have to be classed as rare.
- **commonPokemonPrice** - ``float`` - The reward amount given to a common hunt capture.
- **uncommonPokemonPrice** - ``float`` - The reward amount given to an uncommon hunt capture.
- **rarePokemonPrice** - ``float`` - The reward amount given to a rare hunt capture.
- **ultraRarePokemonPrice** - ``float`` - The reward amount given to a hunt capture that has a lower rarity than the rare value.
- **matchProperties** - ``object`` - A list of properties that should be checked for a hunt to be successful.
  - **ability** - ``boolean`` - Should hunt Pokemon and caught Pokemon have matching abilities?
  - **gender** - ``boolean`` - Should hunt Pokemon and caught Pokemon have matching gender?
  - **nature** - ``boolean`` - Should hunt Pokemon and caught Pokemon have matching nature?
  - **shiny** - ``boolean`` - Should hunt Pokemon and caught Pokemon match shiny (If hunt is shiny, then caught Pokemon must be shiny)?
- **customPrices** - ``list`` - A list of custom Pokemon prices that will ignore the rarity prices.
  - **species** - ``string`` - The species of Pokemon.
  - **form** - ``string`` - The form of the Pokemon (Alolan).
  - **price** - ``float`` - The reward amount a capture of this Pokemon should give.