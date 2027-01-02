# 28. Gear Slots

Build an equipment screen for an adventurer with limited hands, pockets and strength. Role-playing game players use such screens to try outfits without losing items.

**Time:** about 10–15 hours

Before you start, you should know lists, maps (lookup by name) and checking a change before saving it.

## What to build

- Slots are head, left hand, right hand, body, belt 1 and belt 2. The bag holds at most 4 items. Every item is in a slot, the bag or on the ground.
- **Equip** moves a bag item to a chosen slot. Items already there return to the bag. A two-hand item takes both hands.
- The Quiver needs the Reed Bow equipped. If the Bow leaves the hands, the Quiver also returns to the bag.
- Equipped weight must be at most 14.
- **Unequip** returns a slot's item to the bag. **Pick** takes an item from the ground into the bag. **Drop** puts a bag item on the ground.
- Every action is all or nothing: if the final bag or weight breaks a limit, or an item is in the wrong kind of slot, change nothing and say why.
- Armour is the sum of equipped values, plus 1 if both Tin Cap and Pot Lid are equipped.
- Save and load keep every item's place.

## Sample items

| Item | Slot type | Weight | Armour |
| :--- | ---: | ---: | ---: |
| Reed Bow | two hands | 4 | 0 |
| Quiver | belt | 2 | 0 |
| Oak Stick | hand | 3 | 0 |
| Pot Lid | hand | 4 | 2 |
| Lantern | hand | 2 | 0 |
| Tin Cap | head | 2 | 1 |
| Quilt Coat | body | 5 | 3 |
| Iron Apron | body | 11 | 6 |
| Hook | belt | 1 | 0 |
| Rope | belt | 3 | 0 |

Start: left Oak Stick, right Pot Lid, body Quilt Coat, belt 1 Hook. Bag: Reed Bow, Quiver, Tin Cap. Ground: Lantern, Iron Apron, Rope.

## Build and check

1. Weight is 13 and armour 5. Equipping the Quiver or the Cap is refused. Equip the Bow, then Quiver (belt 2), then Cap: weight 14, armour 4.
2. Pick Rope and Lantern. Picking Iron Apron is refused. Equipping Oak Stick (left) is refused, because the bag would hold 5. Drop Lantern and retry: weight 11.
3. Equipping Pot Lid (right) and unequipping the head are both refused. Equip Rope (belt 1): weight 13. Pot Lid is still refused.
4. Drop Reed Bow. Equip Hook (belt 1), unequip head, equip Pot Lid (right), unequip belt 1, then equip Tin Cap. Weight is 14, armour 7, and the bag holds Quiver, Rope, Hook. Save, reload and count all 10 items.

## Hints

- Apply an action to a copy, check every limit, then keep or discard the copy.
- After each change, look for items whose needs are no longer met.

## Extra challenge

Add a button that finds the highest armour outfit within the weight limit.
