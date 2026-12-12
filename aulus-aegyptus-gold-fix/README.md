# Fix: Aulus Aurius Aureus Aegyptus Gold

Fixes a bug in Anno 117 v3.0.2. The legendary specialist **Aulus Aurius Aureus, Auric Auk** does not give the Aegyptus gold fertility to Aegyptus gold mines and gold washers.

## Cause

The item (GUID `144878`) has two buffs:

| Buff | Active | Effect |
| --- | --- | --- |
| `144879` | always | +25% productivity, adds fertility `32027` (Gold Ore, Latium) |
| `144897` | boosted (1,000,000 denarii or more) | +50% productivity, adds fertility `32027` (Gold Ore, Latium) |

The Aegyptus gold buildings (`152204`, `152249`) need fertility `150506` (Gold Ore, Aegyptus). Neither buff adds that fertility, so the specialist never gives them their deposit.

## Fix

`data/base/config/export/assets.xml`:

1. Adds a new `BuildingBuff` (`1711700001`) that adds fertility `150506` at 100%.
2. Adds this buff to the item's base buffs and its boost buffs. The vanilla buffs add `32027` the same way. Latium gold buildings do not need `150506`, so the new buff does not change them.
3. Adds `152204` and `152249` to the item's targets if they are not already listed.

## Install

Copy the `aulus-aegyptus-gold-fix` folder into your Anno 117 mods folder, then enable the mod in the in-game mod manager. The fix works in existing saves, and you can remove the mod safely.
