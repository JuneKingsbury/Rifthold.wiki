Press B to enter Build mode. Buildings are organized into 5 tabs (cycle with Tab/Shift+Tab):

### Walls & Floors
- **Wall** (█) - Blocks movement. 50-90 HP by material. Forms rooms when enclosing an area with doors.
- **Floor** (·) - Cosmetic. Wood, stone, or brick. Makes rooms nicer.
- **Door** (+) - Allows colonist passage. Blocks enemies. Room boundary.
- **Fence** (|) - Lighter wall alternative (20 HP).

### Furniture
- **Bed** (B) - Assign colonists for "slept in bed" mood bonus.
- **Torch** (i) - Light and warmth. Drag-placeable.

### Production
- **Workbench** (C) - Crafting station for weapons, tools, planks, bricks.
- **Cauldron** (F) - Cooking and potion brewing.
- **Food Chest** (S) - Each reduces food spoilage by 15% (stacks to 60%).
- **Anvil** (⌂) - Required for metalworking (iron weapons, armor, tools) and artifact repair.

### Defense
- **Void Wall** (▓) - 120 HP reinforced wall. Requires Void Architecture.
- **Void Door** (▒) - 80 HP reinforced door. Requires Void Architecture.
- **Void Turret** (Y) - 20 damage, range 5. Consumes 5 mana. Requires Void Forging.

### Arcane
- **Research Desk** (R) - Research station. Colonists study here to unlock the tech tree and progress spell tomes.
- **Beast Circle** (A) - Required for taming creatures.
- **Mana Crystal** (W) - Generates 8 mana for the leyline network. Limit 4 (increase with Crystal Capacitor).
- **Glowstone** (L) - Mana-powered light, radius 5. Consumes 2 mana.
- **Enchanting Table** (P) - 1.5x crafting speed. Consumes 4 mana.
- **Ember Ward** (H) - Warms radius 4 in winter. Consumes 3 mana.
- **Arcane Sentinel** (X) - Auto-attacks enemies in range 4. Consumes 3 mana.
- **Ice Box** (I) - Reduces food spoilage by 40% (stacks with chests, max 90%). Consumes 1 mana.
- **Rift Gate** (Ω) - Portal to alternate dimensions. Consumes 6 mana.
- **Artifact Pedestal** (◆) - Place an artifact for area-of-effect buffs. Mana cost varies (1-3).
- **Golem Forge** (Ğ) - Craft golems. Requires Golem Craft research.
- **Forge Core** (⚒) - Center of the Great Forge multi-block structure.
- **Ritual Core** (◎) - Center of the Ritual Circle multi-block structure.

### Rooms
Enclose an area with walls/fences and at least one door to form a room (max 100 tiles). Colonists sleeping in rooms get a mood bonus.

### Complex Structures (Multi-Block)
Late-game buildings that provide powerful bonuses when a specific pattern of tiles surrounds a core piece. Build the core from the Arcane tab, then assemble the pattern around it. Activation is automatic when complete - the core's info panel shows what's missing.

#### Great Forge
**Effect:** 2.5x equipment crafting speed for colonists working within 3 tiles.

```
 ███
 █⚒█    █ = Wall (any material)
 █+█    ⚒ = Forge Core (center)
            + = Door (exactly one side)
```

The Forge Core must be surrounded by walls on all sides except one, which must be a door. Any wall material works (wood, stone, brick, void). The door can be on any of the 4 sides.

#### Ritual Circle
**Effect:** Reduces spell cooldowns by 30% for all colonists within 6 tiles.

```
  █
 █ █
█ ◎ █   █ = Wall (any material)
 █ █    ◎ = Ritual Core (center)
  █
```

The Ritual Core must have walls placed in a diamond pattern at 8 positions: the 4 cardinal directions at distance 2, and the 4 diagonal directions at distance 1. The spaces between can be anything (floor, grass, empty).