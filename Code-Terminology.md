Below are some of the used terminology and abbreviations used in the code.

## Game Objects

### Doodad
Any object that is spawnable, but doesn't have a health bar. Examples are crops, trees, doors

### Unit
Any object that does has a health-bar and can interact with combat

### NPC
Non-Playable Character. Basically any enemy and friendly person in the game that has a health-bar

### Mate
These are commonly called Pets

### Slave
This is the name for vehicles like cars, carts and ships

### Game objects hierarchy
```
GameObject - The most basic entity that exists in a world that has a location, not used directly
|
+--> BaseUnit - Implementes Factions and Buffs, but does not have any stats, not used directly
     |
     +--> Unit - Implements stats, events and skill controllers and general combat related things
     |    |
     |    +--> Character - The player characters
     |    |
     |    +--> NPC - All non-player characters and enemies
     |    |    |
     |    |    +--> Portal (by player) - Special class for handing player created portals
     |    |
     |    +--> Gimmick - These are "doodads" that can move on their own. For example elevators.
     |    |
     |    +--> House - Player housing
     |    |
     |    +--> Shipyard - Like House, but for building ships
     |    |
     |    +--> Mate - Also known as Pets
     |    |
     |    +--> Slave - Also known as Vehicles
     |    |
     |    +--> Transfer - These are the public transportation vehicles that are on a fixed route like carriages and airships
     |
     +--> Doodad - Non-static objects in the world that can be interacted with and furniture
          |
          +--> DoodadCoffer - Specialize furniture for handling Coffers in housing
```

## Game Terms
### Ability
These are the main class combat skill trees

### ActAbility
These are your vocational skills

### Appellations
Also know as ``Titles`` that you can earn

### BmPoints
Also known as ``Loyalty Tokens`` in most version of the game

### Dominion
Internally this is the name for (castle) sieges, not the Guild vs Guild fights.

### Expedition
This is the game's internal name for what most people call a `Guild`
