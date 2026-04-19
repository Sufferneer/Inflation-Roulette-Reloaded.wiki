This is the documentation for all variables of Stage Objects.
## id
**String**<br>
The name of the stage object.

## graphic
**String**<br>
The image path of the stage object's sprite. Located in the `images/game/stages/<STAGE ID>/` folder, excluding the file extension text

## position
**Array of Floats**<br>
The position of the stage object.

## angle
**(OPTIONAL), Float**<br>
The angle (in degrees) of the stage object. Default: `0`

## alpha
**(OPTIONAL), Float**<br>
The transparency of the sprite. `0` for a fully transparent sprite, `1` for a fully opaque sprite. Default: `1`

## flipX
**(OPTIONAL), Boolean**<br>
Whether the sprite is horizontally flipped. Default: `false`

## flipY
**(OPTIONAL), Boolean**<br>
Whether the sprite is vertically flipped. Default: `false`

## blend
**(OPTIONAL), String**<br>
The blending mode of the sprite. Accepted values are:<br>
`"add"`, `"alpha"`, `"darken"`, `"difference"`, `"erase"`, `"hardlight"`, `"invert"`, `"layer"`, `"lighten"`, `"multiply"`, `"normal"`, `"overlay"`, `"screen"`, `"shader"`, `"subtract"`.<br>
Default: `"normal"`

## color
**(OPTIONAL), String**<br>
Hexadecimal value of the color tint of the stage object's sprite, prefixed with a #. Default: `"#FFFFFF"`, Untinted

## antialiasing
**(OPTIONAL), Boolean**<br>
Hexadecimal value of the color tint of the stage object's sprite, prefixed with a #. Default: `"#FFFFFF"`, Untinted

## velocity
**(OPTIONAL), Array of Floats**<br>
Velocity of the stage object by pixels per second. 1: X-Velocity, 2: Y-Velocity. Default: `[0, 0]`

## angularVelocity
**(OPTIONAL), Float**<br>
Angular Velocity of the stage object by degrees per second. Default: `0`

## scrollFactor
**(OPTIONAL), Array of Floats**<br>
The panning factor of the stage object. 1: X-Factor, 2: Y-Factor. Panning factor is the rate at which a sprite moves in relation to the camera. Useful for creating a parallax effect for stage objects. Default: `[1, 1]`

## scale
**(OPTIONAL), Array of Floats**<br>
The scale of the sprite of the stage object. 1: X-Factor, 2: Y-Factor. Default: `[1, 1]`

## updateHitbox
**(OPTIONAL), Boolean**<br>
Whether to update the offsets of the stage object's sprite after scaling. Default: `false`

## animations
**(OPTIONAL), Array of Objects**<br>
The animations for the sprite. Unless `randomAnim` is set to `true`, the first animation will always play.<br>
[[Documentation for Animation Data]](https://github.com/Sufferneer/Inflation-Roulette/wiki/Character-Animation-Documentation#json-animation-format)

## animations
**(OPTIONAL), Array of Objects**<br>
The animations for the sprite. Unless `randomAnim` is set to `true`, the first animation will always play.<br>
[[Documentation for Animation Data]](https://github.com/Sufferneer/Inflation-Roulette/wiki/Character-Animation-Documentation#json-animation-format)

## hideCharacter
**(OPTIONAL), Array of String**<br>
When a character is present in the array, the sprite will be hidden. Leave empty to turn this off. Default: `[]`

## showCharacter
**(OPTIONAL), Array of String**<br>
If hidden, when a character is present in the array, the sprite will be shown. Leave empty to turn this off. Default: `[]`

## respawnTime
**(OPTIONAL), Float**<br>
The number of seconds for the object to "respawn", i.e. return to its original position. Negative values disable this. Default: `-1`

## randomAnim
**(OPTIONAL), Boolean**<br>
Whether to play a random animation when the stage is initialized. Default: `false`

## randomAnimOnRespawn
Whether to play a random animation when it is respawned. Default: `false`

## walkMovement
Walk movement refers to magnitude of the offset applied to the object's position, i.e. how far the object sways or oscillates.<br>
1: X-Position Oscillation Amplitude, 2: Y-Position Oscillation Amplitude.<br>
Default: `[0, 0]`

## walkStep
Period or frequency of the walk movement. Determines how quickly the sway oscillates as the object moves through.<br>
1: Horizontal Step Frequency, 2: Vertical Step Frequency<br>
Default: `[0, 0]`