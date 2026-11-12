### Fork 1.00.001 - WotLK 3.3.5a autoloot modifier hotfix
- Fixed LOOT_OPENED numeric 0 being treated as true by Lua.
- Shift / the configured Auto Loot modifier now correctly reverses Auto Loot instead of being bypassed.

### Fork 1.00.000 - WotLK 3.3.5a backport
- Backported SpeedyAutoLoot 2.0.41 to the 3.3.5a loot API.
- Replaced GetLootSlotType with LootSlotIsItem and corrected GetLootSlotInfo return handling.
- Replaced C_Timer usage with a private OnUpdate scheduler.
- Replaced modern SOUNDKIT fishing playback with the native Wrath sound name.
- Removed the unsupported LOOT_READY event and added 3.3.5a UI_ERROR_MESSAGE handling.
- Preserved original Version 2.0.41 metadata; fork release is tracked separately.

### 2.0.41
- Fix a small stealthy bracket mistake.
### 2.0.40
- Fix C_Var missing from classic
### 2.0.39
- Optimization
### 2.0.38
- Optimizations

### 2.0.37
- Optimization

### 2.0.36
- Classic toc bump

### 2.0.35
- Actual Shadowlands toc bump, oops.

### 2.0.34
- Shadowlands

### 2.0.33
- Added TSM Destroy workaround to address an issue TSM has still not fixed if any fast loot addon is used.