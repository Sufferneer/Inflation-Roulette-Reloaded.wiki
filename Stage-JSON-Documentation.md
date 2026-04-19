This is the documentation for stage JSON files.
## stageCameraZoom
**Float**<br>
The camera zoom multiplier in the stage when focusing on the stage.<br>
Suggested value is `0.8`. Values too small may result in out-of-bound positioning

## characterCameraZoom
**Float**<br>
The camera zoom multiplier in the stage when focusing on a character.<br>
Suggested value is `1.2`.

## cameraBounds
**Array of Floats**<br>
The camera position boundary for the stage.<br>
The first two values are the coordinates of the bounding box. The last two values are the width and height of the bounding box.<br>
Suggested values: `[-640, -240, 2560, 1080]`

## backgroundObjects
**Array of Objects**<br>
Sprites present in the background of the stage. Layered under characters.<br>
[[More information about Stage Objects]](https://github.com/Sufferneer/Inflation-Roulette/wiki/Stage-Object-Documentation)

## characterX
**Array of Floats**<br>
The range of X-Positions of characters. 1: Min, 2: Max<br>
Values will be interpolated when >2 players.

## characterY
**Float**<br>
The Y-Position of all characters. Unlike `characterX`, this value is constant.

## gunY
**Floats**<br>
The Y-Position of the Pump Gun.

## gunScrollFactor
**Array of Floats**<br>
The panning factor of the Pump Gun. Panning factor is the rate at which a sprite moves in relation to the camera. Useful for creating a parallax effect for Sprites.

## tableObjects
**Array of Objects**<br>
Sprites present in the stage. Layered over `backgroundObjects`; over characters but under the Pump Gun.<br>
[[More information about Stage Objects]](https://github.com/Sufferneer/Inflation-Roulette/wiki/Stage-Object-Documentation)

## foregroundObjects
**Array of Objects**<br>
Sprites present in the foreground of the stage. Layered over `tableObjects`.<br>
[[More information about Stage Objects]](https://github.com/Sufferneer/Inflation-Roulette/wiki/Stage-Object-Documentation)
