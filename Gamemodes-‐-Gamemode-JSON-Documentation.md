# Metadata
## color
**String**
Hexadecimal value of the button color of the gamemode, prefixed with a #.

# Cylinder

## cylinderSize
**Integer**
The cylinder's maximum capacity. Default: `6`

## cylinderLiveCount
**Integer**
The number of live bullets in the cylinder. Do not set the value over `cylinderSize`. Default: `1`

## cylinderReloadOnNoLives
**Boolean**
Whether to automatically reload the gun when the cylinder has no live bullets. Default: `true`

## cylinderInitialDamage
**Integer**
The unit of Pressure dealt by live bullets on each reload. Default: `1`

## cylinderDamageChangeOnLive
**Integer**
The change in bullet damage on each live bullet shot. Default: `0`

## cylinderDamageChangeOnBlank
**Integer**
The change in bullet damage on each blank bullet shot. Default: `0`

## cylinderTrueRandomness
**Boolean**
If set to `true`, cylinder mechanics will be disabled and instead uses RNG to determine live shots via this formula:<br>
### $\frac{cylinderLiveCount}{cylinderSize}$<br>
Default: `false`

# Skills

## skillsExhaustible
**Boolean**<br>
Whether skills are deleted upon use. Default: `false`

## skillsFixedPool
**Array of Strings**<br>
The Skills to use for all characters. For example, `["sabotage"]` forces all Characters to only have sabotage. Leave empty if unused. Default: `[]`

## skillsRandomPool
**Array of Strings**<br>
The Skills to give to all characters on specific conditions. If value is `["all"]`, all Skills that is implemented in the game (listed in `skillList.txt`) will be used. Leave empty if unused. Default: `[]`

## skillsCostMultiplier
**Float**<br>
The Confidence cost for all Skills. Costs will be rounded up after calculation. Set to `2` to double the cost; set to `0` to make their cost free. Default: `1`

## skillsReplenishCountOnLive
**Integer**<br>
The number of Skills to give when a live bullet is shot. Default: `0`

## skillsReplenishCountOnBlank
**Integer**<br>
The number of Skills to give when a blank bullet is shot. Default: `0`

# Players
## playerCount
**Integer**<br>
The number of players for the gamemode. Min: `2`, Max: `6`, Default: `4`

# Score Adjustment
## scoreWinBonusMultiplier
**Float**<br>
The multiplier for the Win Bonus in the scoring system.

## scoreEdgingBonusMultiplierRange
**Array of Floats**<br>
The range of multipliers for the Edging Bonus in the scoring system.

## scoreSkillBonusRequirement
**Integer**<br>
The number of skills required to get the full Skill Bonus score.

## scoreSkillBonusMultiplier
**Float**<br>
The multiplier for the Skill Bonus in the scoring system.