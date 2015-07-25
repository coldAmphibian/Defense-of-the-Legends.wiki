##Style Guide
Moving from programming in python, Lua looks like arsegarbage, and knowing how well people write code usually, I know we're going to get terrible code in this project. To try to prevent it, here's a very vague style guide!

Use indentation!
"End" should be placed at the same level as it's start  
Line breaks should be used to separate different "paragraphs" of code
Comment anything that may be slightly obscure

Naming of variable should be very descriptive, leading with a lowercase letter and uppercase for each additional word. `chogathFeastStackCount`  
Just `stack` is not acceptable.

Abilities KV must be placed under abilities/<name of champion>/ability_name.txt , all entrys in smallcase, with spaces replaced by underscores.

E.g: scripts/npc/abilities/ezreal/arcane_shift.txt

modifiers should be placed only on their respective file, even if they are only triggered by another spell or behavior.

Abilities Lua code should be placed under heroes/<name of champion>/ability_name.lua

E.g: vscripts/heroes/ezreal/arcane_shift.lua

All abilities should be coded on their own file, to ease bugfixing and behavior implementations on future patches.

Function names can be something to remember what the function do specifically, on more complex spells, or just the trigger name on more simple spells.

E.g: function OnSpellStart(event)
E.g: function ManaShieldAbsorb(event)

Avoid redundant naming, like "BlitzcrankManaShield".

Avoid repeated calls for Lua API, unless strictly necessary, if you're about to use a API call value multiple times just storage it value on a local variable. This also makes the code cleaner to read

E.g: 
local caster = event.caster
local PID = caster:GetPlayerID()

Hero naming should follow the model: npc_dota_hero_<name> under scripts/npc/heroes/npc_dota_hero_<name>.txt

Use current Ezreal/Blitzcrank/Leona hero file as base to create a new hero, check hero overriding page, and enable the hero on herolist.txt

Additional parametrs on tooltips should be put on UPPERCASE folowed by a ":" without trailing spaces.
E.g.
"DOTA_Tooltip_ability_ezreal_essence_flux_bonus_attack_speed"					"ATTACK SPEED:"

Extra information should be put on green text, using Note0 notation.
E.g.
"DOTA_Tooltip_ability_ezreal_essence_flux_Note0" "If the circumstances permit, Ezreal can increase his own attack speed with Essence Flux."

Also always copy the full content of addon_english.txt into addon_english_utf8.txt in order to git diff keep track of changes

If you want to make a ability a innate, it should be place as Ability4 on the hero(using a AbilityLayout "5")

Then on the ability KV

```
"01"
{
	"var_type"					"FIELD_INTEGER"
	"champion_passive"			"1"
}
```
This will make the spell to auto learn as soon as the hero spawn, and not being upgraded by skill points.

if you want something to scale by level, like Leona innate, you need to add a AbilitySpecial on it's KV like:
```
"02"
{
	"var_type"				"FIELD_INTEGER"  // or FIELD_FLOAT if needed
	"level_scale"				"1 1 2 2 3 3 4 4 5 5 6 6 7 7 8 8 9 9"

}
```
This is a direct 1:1 relationship, 

So level of passive will be 2 in level 3 (third value of Level scale), and level 9 on levels 17 and 18 (17th and 18th index  on level_scale)

Always think on a D.R.Y approach for code (don't repeat yourself), and avoid overly doing this on DataDriven (Keyvalues), because they can't scale with AP/AD and are very limited with special interactions. This makes hard to make a full port of the hero.

Also always use IsChampion() when trying to get champions properties like ability power. If done correctly this will make Rubick to be able to steal these spells in future without breaking the game!