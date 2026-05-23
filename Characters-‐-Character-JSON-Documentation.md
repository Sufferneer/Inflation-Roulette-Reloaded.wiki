# Character JSON Documentation
This document will be split into two parts; one for gameplay variables, and one for sprite variables.
## Gameplay Variables
Gameplay variables are used for determining the Max Pressure, Skills, and other stats used for actual gameplay. Every character's gameplay variables are stored in `data/characters/<CHARATCER ID>/stats.json`.
### "name"
**String**<br>
The displayed name of the character. Used in Character Cards in the Character Selection menu.
### description
**String**<br>
A short description of the character. Usually includes one sentence of their backstory, and one sentence hinting the character's skill. Used in Character Cards in the Character Selection menu.
### maxPressure
**Integer**<br>
The maximum pressure the character can take before being eliminated. Suggested range to be 1 - 9. Untested on values higher than 10, and may affect animations. Value cannot be 0.
### maxConfidence
**Integer**<br>
The maximum confidence the character can be.
### modifiers
**(UNSUPPORTED) Key-Value Pairs**<br>
Alters the intensity of stat changes. Modifiers can be added via this format:
```json
	"modifiers": {
		"liveShotConfidenceChange": -2
	}
```
Adds modifier that changes the decrease in confidence by  `(1 + (-2)) = `**`-1`** when shooting a live shot.
### skills
**Array of Objects**<br>
Skills can be added via this format:
```json
	"skills": [
		{
			"skill": "reload",
			"cost": 2
		},
		{
			"skill": "sabotage",
			"cost": 3
		}
	]
```
Adds Reload (cost: 2 Confidence) and Sabotage (cost: 3 Confidence).
## Sprite Variables
Sprite variables stores all animation data, and some cosmetic variables. They are stored in<br>`data/characters/<CHARATCER ID>/cosmetic.json`.
### "spriteSheets"
**Array of Strings**<br>
File name of sprite sheets to be used in the `images/game/characters/<CHARATCER ID>` folder.
### "animations"
**Array of Objects**<br>
Stores animation data for all animations that is used in the game. For a detailed explanation, see [Character Animation Documentation · JSON Animation Format](https://github.com/Sufferneer/Inflation-Roulette/wiki/Character-Animation-Documentation#json-animation-format)
### "antialiasing"
**Boolean**<br>
Whether the character's sprites are rendered smoothly.
Set this to `false` for pixelated characters.
### "belchThreshold"
**(CURRENTLY UNUSED) Integer**<br>
At which Pressure value will the character play their belching animation.
### "gurgleThreshold"
**Integer**<br>
At which Pressure value will the character starts playing belly gurgle sounds. Set to -1 to forcefully disable this.
### "creakThreshold"
**Integer**<br>
At which Pressure value will the character starts playing balloon stretching sounds. Set to -1 to forcefully disable this.
### "poppingVelocityMultiplier"
**Array of Floats**<br>
Determines how far and up would the character be launched when the character bursts.
The first value is the X velocity while the second value is the Y velocity.
### "poppingGravityMultiplier"
**Float**<br>
The gravity of the character when the character bursts.
### "originPosition"
**Array of Integers**<br>
The bottom center position of the player relative to the top left corner of the idle sprite.
The first value is the X position while the second value is the Y position.
### "cameraOffset"
**Array of Integers**<br>
How much should the camera be offset when focusing on the character.
The first value is the X position offset while the second value is the Y position offset.
For X, negative values move the camera right; positive values move the camera left.
For Y, negative values move the camera up; positive values move the camera down.
### "poppedCameraOffset"
**Array of Integers**<br>
When popped, how much should the camera be offset when focusing on the character.
The first value is the X position offset while the second value is the Y position offset.
### "particleOffset"
**Dictionary of Array of Integers**<br>
Used to determine the position for where particles should spawn relative to the player.<br>
For the positions, the positions are always relative to the player's origin (set at `"originPosition"`).<br>
The keys used are: `"over"`, `"mouth"`, `"navel"`, `"gunShoot"`, and `"gunSkill"`.
#### "over"
Used for skill indicators, amnesia swirls, dizzy swirls
#### "mouth"
Will be used in the future for burping and reflux (basically imagine overinflating, and liquid comes outta your mouth or something, disgusting)
#### "navel"
Used for scrap spawning position. Will be used in the future for navel leakages
#### "gunShoot"
Used for spawing bullet casings when firing gun
#### "gunSkill"
Used for spawning bullet casings when using a skill (sadly cannot be assigned for multiple skills)

Each sub-array is stored in their respective arrays. The first array is used when the character's pressure is at 0; the second array is used for 1, and so on. The last array is used when the character is inflated, and the array before the last array is used when the character is popped. 

You must include all values even if your character has popping disabled.

The resulting redundant value will not be used, so you can just set it to `[0, 0]`.

#### Example
```
"particleOffsets": {
    "over": [
       [0, -480],
       [0, -480],
       [0, -480],
       [0, -480],
       [0, -480],
       [-160, -180],
       [-100, -460]
    ],
    "mouth": [
       [0, -340],
       [0, -340],
       [0, -340],
       [0, -350],
       [0, -360],
       [-100, -70],
       [-80, -350]
    ],
    "navel": [
       [10, -220],
       [40, -215],
       [70, -210],
       [100, -205],
       [130, -200],
       [40, -90],
       [150, -150]
    ],
    "gunShoot": [
       [0, -310],
       [0, -310],
       [0, -310],
       [0, -330],
       [0, -350],
       [0, 0],
       [0, 0]
    ],
    "gunSkill": [
       [0, -250],
       [0, -250],
       [0, -250],
       [0, -290],
       [0, -330],
       [0, 0],
       [0, 0]
    ]
}
```