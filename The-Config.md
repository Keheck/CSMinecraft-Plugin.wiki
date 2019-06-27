There are various configurable values for CSMinecraft.

Damage values: These values are used to calculate the damage for each player in the current game when the tnt explodes.
The formula looks like this: damage=distance*damageFalloff+highestDamage
* damageFalloff: Each block the subject of the calculation is away from the tnt, the damage drops by the given amount (direct distance is used).
* highestDamage: The value repesents the damage recieved when stood 0 blocks away from the tnt.

Hub values: These values are used by CSMinecraft to determine where to teleport players when a game stops (either naturally by a team wining or a draw or by a moderator forcefully stopping the game).
* world: The name of the world to teleport players to
* x: The x-coordinate of the position
* y: The y-coordinate of the position
* z: The z-coordinate of the position