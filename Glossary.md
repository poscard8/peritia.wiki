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
Period can be any positive integer and offset can be any integer between `-(a - 1) < b < a - 1`. This function will return the integers `-5, 5, 15, 25, 35...`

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
# C
# D
# E
# F
# G
# H
# I
# J
# K
# L
## Level Layout
Level layouts determine how the level/milestone buttons are placed on the skill menu. The allowed values are `"snake"` (default), `"star"`, and `"line"`.

* Snake: Recommended for skills with max level **40 or higher.**
* Star: Recommended for skills with max level **20-40.** Picking a max level value that is a multiple of 5 is ideal.
* Line: Recommended for skills with max level **20 or lower.**

<img src="https://github.com/poscard8/peritia/blob/main/images/snake_layout.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/main/images/star_layout.png" width="400" alt="">
<img src="https://github.com/poscard8/peritia/blob/main/images/line_layout.png" width="400" alt="">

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

# Q
# R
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

# T
# U
# V
# W
# X
# Y
# Z