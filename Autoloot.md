**Must know about @autoloot**

* @autoloot → Toggle ON/OFF
* @autoloot 100 → Loot all items
* @autoloot 0 → Loot nothing
* @autoloot [1–100] → Loot items depending on drop rate %
➡ Example: @autoloot 50 → Loot items with 50% drop rate or below

**@aloottype (Loot by Item Type)**

* @aloottype +0 → Healing items (potions, herbs)
* @aloottype +2 → Usable items (scrolls, food, buffs)
* @aloottype +3 → Misc/Etc (craft mats, junk)
* @aloottype +4 → Armor
* @aloottype +5 → Weapons
* @aloottype +6 → Cards
* @aloottype +7 → Pet Eggs
* @aloottype +8 → Pet Gear
* @aloottype +10 → Ammunition
* @aloottype reset → Reset filter
* @aloottype → Show current settings

**@alootid (Loot Specific Item)**

* Loot only 1 item you want (best for farming mats)
* Use @ii or @iteminfo to find item ID

* Example: @alootid +757 → Loot Rough Elunium
* Example: @alootid +rough elunium → Loot Rough Elunium

**@Boton Looting Config (Manual Ground Looting)**

* Saves setup after logout
* Slower, items must be picked from ground

Setup Steps:
* @boton -> Configuration -> Items Pickup Selection -> Pick up configuration -> Pickup every item -> Loot all items near you
* @boton -> Configuration -> Items Pickup Selection -> Add an item -> [item ID] -> Loot specific items only