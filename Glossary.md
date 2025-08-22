# A
## At Function
At functions define the levels/numbers something is at. They can return a single integer or multiple integers. They have 6 types:

**Single**

This function returns a single integer and is written as shown:

```json
{
  "at": 17
}
```
In this case, `17` is our at function. Note that this is an integer and **not** a string. If we define a reward here, that reward will only be available at level 17.

**From**

This function returns all the integers equal to or greater than our input integer. Written as follows:

```json
{
  "at": "30->"
}
```
In this case, `"30->"` is our at function. If we define a reward here, that reward will be available at levels 30 or higher. So our input number is included.

**To**

This function returns all the integers equal to or less than our input integer. Written as follows:

```json
{
  "at": "->30"
}
```
In this case, `"->30"` is our at function. If we define a reward here, that reward will be available at levels 30 or lower. Our input number is included.

**Range**

This function returns all the integers in a certain range.

```json
{
  "at": "20->40"
}
```
If we define a reward here, that reward will be available between levels 20 and 40. 20 and 40 are included.

**List**

This function returns all the integers in a given list.

```json
{
  "at": [3, 5, 7, 10]
}
```
All elements of the JSON array should be integers. This function works very similar to the single function, but has multiple numbers.

**Periodic**

This function returns all the integers that can be written as `ax+b` where `a` is the period and `b` is the offset. Written as follows:

```json
{
  "at": {
    "period": 10,
    "offset": 5
  }
}
```
Period can be any positive integer and offset can be any integer between `-(a - 1) < b < a - 1`. Default value of offset is `0`. This function will return the integers `-5, 5, 15, 25, 35...`

However, we can add a `startFrom` option which acts as a lower boundary.

```json
{
  "at": {
    "period": 10,
    "offset": 5,
    "startFrom": 25
  }
}
```
Now, this function will return the values `25, 35, 45...`. The value of `startFrom` is included but it does not have to be an integer this function returns. Passing `20` would return the same values.

# B
## Block Input
Block inputs are filters for blocks and have three types:

**Single**

This one accepts a single block.

```json
{
  "input": "minecraft:stone"
}
```

**Tag**

This one accepts all blocks in a given block tag.

```json
{
  "input": "#minecraft:logs_that_burn"
}
```

**Advanced**

This one also accepts a single block but also check the block's properties. 

Some blocks have properties like direction, age, powered, etc. All of these can be serialized as strings. An example block input is as follows:

```json
{
  "input": {
    "block": "minecraft:carrots",
    "properties": [
      "age=7"
    ]
  }
}
```
Carrots have an `age` property which goes from 0 to 7. 7 means fully grown. In this case, only fully grown carrots are accepted.

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/property.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/property_2.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/property_3.png" width="400" alt="">

An xp source uses this block input, and only works when the carrots are fully grown.

To invert a property test, simply add `!` at the beginning.

`"age=7"` -> `"!age=7"`

If we did it like this, only premature carrots would give xp.

**Note:** If a property is not included in a block input, its value will be ignored.


# C
## Chest Luck
Chest luck is an attribute that allows players to gain additional loot from loot chests _(shipwreck chests, village chests, etc.)_. It does not work on player-made chests.

It works by providing bonus rolls depending on the attribute value. Suppose we have a Chest luck value of `n`. Let's write `n` as `100a+b` where `a` and `b` are integers and `0 ≤ b < 100`.

Suppose `c = 100 - b`. Now we have a:
* `c%` chance of getting `a` bonus rolls
* `b%` chance of getting `a + 1` bonus rolls

If our chest luck is `127`, then:
* `n = 127`
* `n = 100 * 1 + 27`
* `a = 1, b = 27`
* `c = 73`
* `73%` chance of getting `1` bonus roll _(Total: **2** rolls)_
* `27%` chance of getting `2` bonus rolls _(Total: **3** rolls)_

This process is explained -in a simpler way- in the profile menu.

Here is Chest Luck in action:

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/chest_luck.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/chest_luck_2.png" width="400" alt="">

***
## Conditions
Conditions determine whether a recipe/advancement/etc. should be loaded. Peritia resources also support conditions.

See the [Forge wiki](https://docs.minecraftforge.net/en/1.20.x/resources/server/conditional/#conditionally-loaded-data) for more info.

***
## Config Condition
See: [Conditions](https://github.com/poscard8/peritia/wiki/Glossary/#conditions)

Peritia adds a new condition type that is based on config values. Config conditions have 2 requirements:
* The config value has to be a **boolean.**
* The config value has to be based on the **server.**

Example usage (in a JSON array):

```json
{
  "conditions": [
    {
      "type": "peritia:config",
      "config": "poscardsskills:hasMiningSkill"
    },
    {
      "type": "peritia:config",
      "config": "poscardsskills:hasCombatSkill",
      "invert": true
    }
  ]
}
```
`"peritia:config"` is the type, it is a constant. `"poscardsskills"` is the mod ID, `"hasMiningSkill"` and `"hasCombatSkills"` are config IDs. So, the format for configs is `"<mod ID>:<config ID>"`.

Although you could use a `"forge:not"` condition to wrap it, this condition also supports an `"invert"` parameter, which is self-explanatory.

For these example conditions to be met, Mining should be loaded **and** Combat should not be loaded.

***
## Crit Damage
Crit Damage is the attribute that determines how much damage the player will deal by critical hits.

A value of `n` would result in a `(100 + n)%` multiplier, meaning that critical hits will deal `n%` more damage than regular hits. Since critical hits deal **50%** more damage in vanilla, the default value of Crit Damage is **50.**

# D
## Data XP Source Function
See: [XP Source Function](https://github.com/poscard8/peritia/wiki/Glossary/#xp-source-function)

Data xp source functions are similar to regular ones, but they only return data xp sources. They are only used in commands, more specifically `/peritia xp_source reset`. They have 4 types, 3 of which are written the same with regular xp source functions. The 4th one is explained below.

**Type Based**

This returns all xp sources of a specific type. _(peritia:block, peritia:entity, etc.)_

`/peritia xp_source reset SomePlayer $peritia:block`

`peritia:block` is our type key, `$` is there to specify that this is a type-based function.

# E
## Entity Input
Entity inputs are filters for entities and are written as strings. Two examples are shown below:

```json
{
  "input": "minecraft:creeper"
},
{
  "input": "#minecraft:raiders"
}
```
The first input only accepts entities of a specific type: Creeper. The second one is a tag and accepts all entities in the tag `minecraft:raiders`. Don't forget the `#` when using tags.
***
## Experience Reward
This reward gives players Minecraft XP _(green orbs)_, **not** Skill XP. The format is simple:

```json
{
  "at": "11->25",
  "xp": 10
}
```
* `at`: Takes an [At Function](https://github.com/poscard8/peritia/wiki/Glossary/#at-function). In this case, the reward is available between levels 11-25.
* `xp`: The amount of experience points.

***
## Extra Crit Chance
This is an attribute that allows players to deal critical hits when they are not supposed to.

A value of `n` grants a `n%` chance to convert non-critical hits to critical hits.

**Note:** High values _(closer to 100)_ of this attribute will make the Minecraft combat less skill-based as it will make manually hitting criticals less rewarding. Therefore it is recommended to keep the value of this attribute low.
# F
# G
# H
## Hint
See: [Text](https://github.com/poscard8/peritia/wiki/Glossary/#text)

A hint is a simplified form of a text. It can be written in 2 forms: String and JSON object. A JSON object example is shown below.

```json
{
  "hint": {
    "text": "Hello",
    "color": "gold",
    "italic": true
  }
}
```
This is formatted just like a regular text and will return this text:

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/text.png" height="80" alt="">

Now, here's a string example:

```json
{
  "hint": "this MIGHT be translated"
}
```
This will result in a translatable and gray text with no additional formatting.

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/text_2.png" height="80" alt="">

### Multiple Hints
Hints are not used by themselves. An array of hints are used to make a description. The formatting is as follows:

```json
{
  "hints": [
    "hint.poscardsskills.village_chests",
    {
      "text": "Hello",
      "color": "red",
      "bold": true
    },
    "sneaky golem"
  ]
}
```
We have 3 hints inside of this JSON array. These are the result texts:

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/hints.png" height="152" alt="">

`"hint.poscardsskills.village_chests"` had a translation in the `en_us.json` file, therefore it is translated. `"sneaky golem"` is not translated as it did not have a translation.

# I
## Item Input
Item inputs are filters for items and are written as strings. Two examples are shown below:

```json
{
  "input": "minecraft:iron_sword"
},
{
  "input": "#minecraft:swords"
}
```
The first input only accepts a single item: Iron Sword. The second one is a tag and accepts all items in the tag `minecraft:swords`. Don't forget the `#` when using tags.

***
## Item Lock
Item locks make certain items unusable if the player has not met the skill requirements. Example usage is shown below. Let's say this item lock is used for the Mining skill.

```json
{
  "itemLock": "minecraft:iron_pickaxe,30"
}
```
The format is `"<item key>,<skill level>"`. In this case, Iron Pickaxe is locked behind Mining 30. If the player doesn't have Mining 30, they will not be able to break blocks or hit mobs with an Iron pickaxe.

**Note:** Item locks only properly work for tools and weapons.

**Note:** Multiple skills can have item locks for the same item.

Item locks also support [conditions](https://github.com/poscard8/peritia/wiki/Glossary/#conditions). An example is shown below:

```json
{
  "itemLock": {
    "lock": "minecraft:netherite_pickaxe,40",
    "conditions": [
      {
        "type": "peritia:config",
        "config": "poscardsskills:lockNetheriteGear"
      }
    ]
  }
}
```
`"lock"` takes the basic string form of the item lock, `"conditions"` takes an array of conditions. In this case, Netherite Pickaxe is only locked if `lockNetheriteGear` is true.

### Multiple Item Locks
Item locks are always used in a JSON array. Example usage is shown below.

```json
{
  "itemLocks": [
    "minecraft:iron_pickaxe,30",
    {
      "lock": "minecraft:netherite_pickaxe,40",
      "conditions": [
        {
          "type": "peritia:config",
          "config": "poscardsskills:lockNetheriteGear"
        }
      ]
    }
  ]
}
```

***
## Item Reward
Item rewards give players items when claimed. The format is shown below:

_(Peritia 1.3.0+)_
```json
{
  "at": 5,
  "item": "poscardsskills:golden_rune",
  "count": 3
}
```
* `at`: Takes an [At Function](https://github.com/poscard8/peritia/wiki/Glossary/#at-function). In this case, the reward is only available at level 5.
* `item`: Takes an item key. Vanilla item keys start with `minecraft:`. _(Example:_ `minecraft:iron_ingot`_)_
* `count`: The count of the given item. Default value is `1`.
* `nbt`: The additional data _(durability, enchantments, custom things, etc.)_ of the given item. This is an optional parameter, redundant for most items.

This reward will give 3 Golden Runes to the player.

Another example:

```json
{
  "at": [15, 20],
  "item": "minecraft:enchanted_book",
  "nbt": {
    "StoredEnchantments": [
      {
        "id": "minecraft:sharpness",
        "lvl": 4
      }
    ]
  }
}
```
This reward will give a single Sharpness IV book.

# J
# K
# L
## Level Layout
Level layouts determine how the level/milestone buttons are placed on the skill menu. The allowed values are `"snake"` (default), `"star"`, and `"line"`.

* Snake: Recommended for skills with max level **40 or higher.**
* Star: Recommended for skills with max level **20-40.** Picking a max level value that is a multiple of 5 is ideal.
* Line: Recommended for skills with max level **20 or lower.**

<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/snake_layout.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/star_layout.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/1.20.1/images/line_layout.png" width="400" alt="">

Example usage:

```json
{
  "levelLayout": "star"
}
```
***
## Level XP Function
See: [Polynomial](https://github.com/poscard8/peritia/wiki/Glossary/#polynomial)

This determines the amount of XP the player needs to level up the skill. It has 2 parameters: `polynomial` and `round`. An example is shown below:

```json
{
  "levelXpFunction": {
    "polynomial": [4, 7.5, 10],
    "round": false
  }
}
```
`polynomial` calculates the base value. Our polynomial is `4x^2 + 7.5x + 10`. Suppose we are trying to level up to 13. For `x = 13`, the polynomial would have the value `783.5`. Since `round` is false, this value will be rounded to the closest integer, which is `784`. 

Let's use the same function but with rounding:

```json
{
  "levelXpFunction": {
    "polynomial": [4, 7.5, 10],
    "round": true
  }
}
```
Our base value is `783.5` as calculated before. `round` rounds this value to the multiples of `25, 50, 100, 250...` depending on how big it is. In this case, `783.5` will be rounded to `800`.

 
# M
# N
# O
# P
## Polynomial
Polynomials are used to determine how many XP the player needs to gain to level up their skills/legacy. They are written as JSON arrays.

```json
{
  "polynomial": [3, -0.5]
}
```
This polynomial is `3x - 0.5`. `3` and `-0.5` are the coefficients of this polynomial. Here are other examples:

```json
{
  "polynomial": [-2.4, 11, 11, -5]
}
```
This polynomial is `-2.4x^3 + 11x^2 + 11x - 5`.

```json
{
  "polynomial": [5]
}
```
This polynomial is `5`.

To write a polynomial like `x^4 + x^2 + 1` where there isn't an element for each degree, rewrite the polynomial as `x^4 + 0x^3 + x^2 + 0x + 1` and write the coefficients.

```json
{
  "polynomial": [1, 0, 1, 0, 1]
}
```
***
## Priority
Priority determines which skill is going to be placed when multiple skills are registered to the same [Skill Position](https://github.com/poscard8/peritia/wiki/Glossary/#skill-position). It has 3 values: `"high"`, `"normal"` (default), and `"low"`. Example usage:

```json
{
  "priority": "low"
}
```
All the skills in Poscard's Skills have low priority, meaning that they can be overridden. If 2 skills have the same priority, the skill whose file is read first will be registered.
***
## Proportions
Proportions are 2 dimensional planes used in texture rendering. They can represent size or offset. They are written as follows:

```json
{
  "offset": "-4,4"
}
```
The key can be different things, not just `"offset"`. `"-4,4"` represents the proportions here. Our x offset is `-4` and y offset is `4`. If the number(s) are positive, **do not** put `+` at the beginning. Here is another example:

```json
{
  "size": "256,212"
}
```
This represents a size of `256x212`. Pay attention to put `,` in the middle and not `x`.


# Q
# R
## Resource Input
Resource inputs can filter resources like advancements, recipes, etc. They have 2 types:

**Single**

This one accepts a single key. An example is shown below.

```json
{
  "input": "minecraft:iron_ingot_from_smelting_iron_ore",
}
```
`"minecraft:iron_ingot_from_smelting_iron_ore"` is a recipe key, and this input only accepts this recipe.

**Advanced**

Advanced resource inputs have 2 parameters: `modId` and `contains`. Both are mandatory and take strings.

```json
{
  "modId": "poscardsskills"
}
```
This one accepts any resource with the namespace `poscardsskills`.

```json
{
  "contains": "story"
}
```
This one accepts any resource that contains the string `"story"` in its path. _(path is the part after _`:`_)_

```json
{
  "modId": "poscardsskills",
  "contains": "story"
}
```
This one accepts any resource with the namespace `poscardsskills` that contains the string `"story"` in its path. **Both** conditions need to be met.

***
## Reward
Skills can have rewards, which have 3 types:
* [Item Reward](https://github.com/poscard8/peritia/wiki/Glossary/#item-reward): Gives items to the player.
* [Experience Reward](https://github.com/poscard8/peritia/wiki/Glossary/#experience-reward): Gives experience to the player.
* [Text Reward](https://github.com/poscard8/peritia/wiki/Glossary/#text-reward): Does not do anything but displays a text.

### Multiple Rewards
Rewards are not used by themselves but rather in a JSON array. Example usage:

```json
{
  "rewards": [
    {
      "at": 5,
      "item": "poscardsskills:golden_rune",
      "count": 3
    },
    {
      "at": "11->25",
      "xp": 10
    },
    {
      "at": {
        "period": 4
      },
      "text": "Nuke Powder",
      "color": "dark_blue",
      "italic": true,
      "underlined": true,
      "obfuscated": false
    }
  ]
}
```




# S
## Skill Function
Skill functions define skills. They are written as strings and are used in commands and XP sources.

**Single**

This function returns a single skill. Written as follows:

```json
{
  "skill": "poscardsskills:mining"
}
```
`/skill add SomePlayer poscardsskills:mining 3 level`

This function will return the Mining skill. If the namespace is `minecraft` or `poscardsskills` and the mod Poscard's Skills is loaded, you can skip it entirely.

```json
{
  "skill": "mining"
}
```
`/skill add SomePlayer mining 3 level`

**Double**

This function returns **two** skills. Written as follows:

```json
{
  "skill": "poscardsskills:mining,poscardsskills:combat"
}
```
`/skill add SomePlayer mining,combat 67 xp`

The `,` between skill keys is important. The 2 skills cannot be the same.

This function will return the Mining skill and the Combat skill.

**All**

This function returns **all** skills. Self-explanatory.

```json
{
  "skill": "all"
}
```
`/skill add SomePlayer all 10 xp`

**Special**

These functions return different skills depending on the context. The only special skill functions are:
* Highest `highest`: The skill the player has the most weight on. _(Weight = Total XP * Skill Weight Multiplier)_
* Lowest `lowest`: The skill the player has the least weight on.
* Median `median`: The median skill when the skills are sorted based on weight.
* Random `random`: A random skill.

Highest, lowest, and median functions are **not** recommended for XP sources.

```json
{
  "skill": "random"
}
```
`/skill add SomePlayer lowest 2 level`
***
## Skill Position
Skills are registered to a 9x3 grid. The axes are shown below. Green spots are occupied by Poscard's Skills.

![](https://github.com/poscard8/peritia/blob/1.20.1/images/skill_position.png)

Skill positions are written as strings.

```json
{
  "position": "-1,1"
}
```
This would place the skill at the yellow spot.

![](https://github.com/poscard8/peritia/blob/1.20.1/images/skill_position_2.png)

***
## Skill Requisite
Skill requisites test whether the player has met a skill requirement or not. They have 3 types which all follow a simple string format: `"<skill key>,<level>"`.

**Any**

For this requisite, you pass `any` as the skill key. Example usage:

```json
{
  "requisite": "any,10"
}
```
This tests if the player has **any skill** at level 10 or above.

**All**

The skill key for this is `all`. Example usage:

```json
{
  "requisite": "all,10"
}
```
This tests if the player has **all skills** at level 10 or above.

**Single Skill**

This one checks a single skill. Example usage:

```json
{
  "requisite": "poscardsskills:social,12"
}
```
This tests if the player has the skill Social `poscardsskills:social` at level 12 or above.

**Note:** If a skill requisite is related to an unloaded skill or there are no loaded skills, the player will always pass it.

### Multiple Skill Requisites
Skill requisites are often used in JSON arrays. An example is shown:

```json
{
  "requires": [
    "poscardsskills:social,12"
    "any,20"
  ]
}
```
This tests **all** of the given requisites, not just a single one. The player has to have a skill at level 20 or above **and** Social at 12 or above to pass these.

**Note:** If the existing requisites make another requisite redundant, the redundant one will not be loaded.

Example: `"all,10"` makes `"any,10"` redundant. If you have all skills at level 10, then you have 1 or more skill at level 10.
`"any,30"` makes `"any,10"` redundant. If you have a skill at level 30 or above, then you have a skill at level 10 or above.

***
## Structure Input
Structure inputs filter structures and are written as strings. Examples are shown below:

```json
{
  "input": "minecraft:fortress"
},
{
  "input": "#minecraft:village"
}
```
The first input only accepts structures of a specific type: Nether Fortress. The second one is a tag and accepts all structures in the tag `minecraft:village`. Don't forget the `#` when using tags.

# T
## Text
Texts are used everywhere in Peritia and creators can create custom texts with JSON.
[This website](https://misode.github.io/text-component/) by Misode allows you to create your own texts.
After you create your text, you can copy the JSON object at the bottom-right corner and use it elsewhere. 

`Text` option creates **untranslatable** texts while `Translate` option creates **translatable** texts.
* Translatable: Translated into different languages as long as the translation is written on the language file. _(Item names, Block names, etc.)_
* Untranslatable: Not translated into different languages. _(Player names)_
***
## Text Reward
See: [Text](https://github.com/poscard8/peritia/wiki/Glossary/#text)

Text rewards do not do anything but display a text on the skill menu. It can be used for utility purposes.

Start by creating your text with [this website](https://misode.github.io/text-component/) by Misode. The options `String`, `Block`, `Entity`, `List` are not supported. After you create your text, copy the generated JSON object at the bottom-right corner. An example is shown below.

_(Peritia 1.3.0+)_
```json
{
  "text": "Nuke Powder",
  "color": "dark_blue",
  "italic": true,
  "underlined": true,
  "obfuscated": false
}
```
Now, add an [At Function](https://github.com/poscard8/peritia/wiki/Glossary/#at-function) to this JSON object.

```json
{
  "at": {
    "period": 4
  },
  "text": "Nuke Powder",
  "color": "dark_blue",
  "italic": true,
  "underlined": true,
  "obfuscated": false
}
```
We're done. This is a text reward available at every 4th level.


# U
# V
## Visibility
Visibility determines whether an XP source is shown or hidden on the given encyclopedia. It has 3 values:

* Default `"default"`: Shows the XP source if the player has discovered it or is in Creative mode.
* Show `"show"`: Always shows the XP source.
* Hide `"hide"`: Always hides the XP source.

Example usage:

```json
{
  "visibility": "show"
}
```

# W
## Wisdom
Wisdom is an attribute that makes players gain more skill XP. 

Suppose we have a Wisdom value of `n`. Our skill multiplier will be `(100 + n)%` which is essentially `(100 + n) / 100` or `1 + (n / 100)`.
Then suppose we gain `m` xp. The final value will be `m * (1 + (n / 100))` rounded.

Suppose `n = 32` and `m = 20`. The calculated XP value will be `26.4`, which will be rounded to `26`. We will gain **26** XP.


# X
## XP Source Function
XP source functions are similar to [skill functions](https://github.com/poscard8/peritia/wiki/Glossary/#skill-function), but return a set of xp sources instead. They are only used in commands and have 3 types:

**Single**

This returns a single xp source by it's key. Example usage:

`/peritia xp_source cover SomePlayer poscardsskills:mining/mineral`

`poscardsskills:mining/mineral` is the key of our xp source.

**Skill Based**

This returns all xp sources related to the given skill. Example usage:

`/peritia xp_source discover SomePlayer #poscardsskills:mining`

`poscardsskills:mining` is the skill key, and the `#` is there to specify that this is a skill key instead of a xp source key.

**All**

Returns all xp sources. Example usage:

`/peritia xp_source discover SomePlayer all`

# Y
# Z