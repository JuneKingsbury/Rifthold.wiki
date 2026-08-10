### Terrain Types
- **.** Grass - Normal speed.
- **,** Dirt - Normal speed.
- **#** Rock - Slow (4x move cost). Can't build on it.
- **▲** Tall Rock - Impassable. Natural chokepoints.
- **~** Water - Slow (3x move cost). Can't build on it.

### Map Generation
Each map is procedurally generated with: dirt patches, rock formations (with stone/iron ore/runite deposits), mountain ranges (impassable spines), forests, a winding river, and ancient ruins (pre-built structures you can repair). Resource deposits spawn tiered: ~50% stone, ~30% iron ore, ~20% runite.

### Map Symbols Reference
```
.  Grass           ,  Dirt            #  Rock (slow)
▲  Tall Rock       ~  Water (slow)    T  Tree
o  Deposit (stone/iron/runite)  @  Colonist  G  Golem
R  Raider          E  Void Enemy      V  Void Nexus
▓  Void Wall       ▒  Void Door       Y  Void Turret
Ω  Rift Gate       S  Food Chest      I  Ice Box
◆  Artifact Pedestal  ⌂  Anvil        
Ğ  Golem Forge     ⚒  Forge Core      ◎  Ritual Core
⚑  Rally Point     *  Turret Beam
```