## Overview
The equipment system provides character progression through items that boost stats. Equipment scales with player series (level) and includes a rarity system for special drops.

## Equipment Rarity System

### Rarity Levels
- **COMMON** (1.0x multiplier) - Standard equipment drops
- **UNCOMMON** (1.2x multiplier) - 20% stat boost
- **RARE** (1.5x multiplier) - 50% stat boost  
- **EPIC** (2.0x multiplier) - 100% stat boost
- **LEGENDARY** (3.0x multiplier) - 200% stat boost

### Boss Drop Rarity Chances
- Legendary: 5%
- Epic: 15%
- Rare: 30%
- Uncommon: 30%
- Common: 20%

Regular equipment drops are always COMMON rarity unless generated from a boss.

## Equipment Types & Base Stats

Each equipment type provides specific stat bonuses based on player series:

### Base Stat Formula
```
baseStat = (playerSeries * 2 + 5) * statMultiplier * randomVariance(0.8-1.2)
```
- `statMultiplier`: 1 for "+", 2 for "++"

### Equipment Stats by Type

| Type | Stats | Formula |
|------|-------|---------|
| **Laptop** | Hustle +, Tech Debt ++, NDAs + | (series*2+5)*[1,2,1] |
| **Bike** | Agility ++ | (series*2+5)*2 |
| **Phone** | Synergy ++ | (series*2+5)*2 |
| **Headphones** | Tech Debt + | (series*2+5)*1 |
| **Jacket** | Luck + | (series*2+5)*1 |
| **Backpack** | Inventory Limit | 10+(series*5) ±2 |
| **Gloves** | Synergy ++, Hustle ++, Agility ++ | (series*2+5)*2 each |
| **Helmet** | NDAs ++ | (series*2+5)*2 |

## Inventory System

### Inventory Limits
- **Default** (no backpack): 5 items maximum
- **With Backpack**: Based on backpack's `inventoryLimit` stat
- **Backpack Formula**: `10 + (playerSeries * 5) ± 2 slots`

### Inventory Behavior
When inventory reaches capacity:
1. System warns player inventory is full
2. **Automatically sells ALL inventory items**
3. Displays money earned from forced sale
4. Adds new item to now-empty inventory

This creates strategic decisions:
- Higher series = better backpacks = more inventory space
- Players must manage inventory or lose items
- Forces engagement with selling mechanics

## Equipment Value Calculation

### Base Value Formula
```
value = (runway*10 + hypeEnergy*8 + hustle*12 + agility*12 + 
         ndas*6 + luck*8 + synergy*8 + techDebt*3 + 
         busFactor*50 + inventoryLimit*25) * rarityMultiplier
```

### Rarity Value Multipliers
- Common: 1.0x
- Uncommon: 1.5x
- Rare: 2.5x
- Epic: 4.0x
- Legendary: 7.0x

Minimum value: $50

## Equipment Slots

Characters have 8 equipment slots, one for each type:
- Laptop
- Bike
- Phone
- Headphones
- Jacket
- Backpack
- Gloves
- Helmet

Only **one item per slot** can be equipped. Equipping a new item automatically unequips the old one and returns it to inventory.

## Usage Examples

### Generate Equipment for Player
```cpp
EquipmentGenerator equipGen;
equipGen.loadWordLists("config/equipment/");

// Regular equipment for player at series 3
Equipment laptop = equipGen.generateSpecificEquipmentForPlayer(
    EquipmentType::LAPTOP, 
    player.getSeries()
);

// Boss drop with enhanced rarity
Equipment bossDrop = equipGen.generateBossDropEquipment(player.getSeries());
```

### Equip and Manage Items
```cpp
// Purchase and equip
if (player.purchaseEquipment(laptop)) {
    player.equipItem(laptop);  // Automatically unequips old laptop
}

// Check inventory status
player.printInventoryStatus();

// Sell equipment
player.sellEquipmentByIndex(0);  // Sell first item in inventory
player.sellAllEquipment();       // Sell all unequipped items
```

### Inventory Limit Example
```cpp
// Player at series 1 with backpack
Equipment backpack = equipGen.generateSpecificEquipmentForPlayer(
    EquipmentType::BACKPACK, 1
);
// inventoryLimit = 10 + (1 * 5) ± 2 = 13-17 slots

// Player at series 5 with backpack  
Equipment bigBackpack = equipGen.generateSpecificEquipmentForPlayer(
    EquipmentType::BACKPACK, 5
);
// inventoryLimit = 10 + (5 * 5) ± 2 = 33-37 slots
```

## Integration with Combat

### Monster Drops
```cpp
MonsterGenerator monsterGen;
Monster boss = monsterGen.generateBoss(player.getSeries());

// After defeating boss:
if (boss.health <= 0) {
    Equipment drop = equipGen.generateBossDropEquipment(player.getSeries());
    player.addEquipmentToInventory(drop);
    std::cout << "Boss dropped: " << drop.name << std::endl;
}
```

### Death/Bankruptcy System
When player runs out of runway:
1. All inventory items liquidated (60% value)
2. All equipment liquidated (60% value)
3. All equipped items removed and liquidated
4. All money confiscated
5. Runway reset to 1 for survival

## Stat Recalculation

Character stats automatically recalculate when:
- Equipment is equipped
- Equipment is unequipped
- Player levels up

```cpp
// Stats = baseProfile + equipped items
void Character::recalculateStats() {
    profile_ = baseProfile_;
    
    for (const auto& slot : equippedItems_) {
        profile_.runway += slot.second.runway;
        profile_.hustle += slot.second.hustle;
        // ... all other stats
    }
}
```

## Best Practices

1. **Always equip a backpack** - Inventory management is critical
2. **Upgrade backpack with series** - Higher levels need more inventory space
3. **Sell low-rarity duplicates** - Keep legendary items, sell common ones
4. **Match equipment to playstyle** - Hustle for attack, Agility for defense
5. **Boss drops are valuable** - Always worth the risk for enhanced rarity chances

## Missing Files Needed

Create these text files in `config/equipment/`:
- `adjectives.txt` - Adjectives for names (Advanced, Quantum, etc.)
- `materials.txt` - Materials for names (Carbon, Titanium, etc.)
- `suffixes.txt` - Suffixes for names (X1, Pro, Max, etc.)

Default values are hardcoded if files are missing.
