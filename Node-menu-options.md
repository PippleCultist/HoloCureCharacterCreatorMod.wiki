# Center to Nodes
This will center your screen to where your nodes are. Useful if you can't find them.

# Spawn Projectile
<img width="427" height="122" alt="SpawnProjectile" src="https://github.com/user-attachments/assets/2da6acbe-f7b8-4ebd-bb05-1c796786f6f4" />

## Input

Code input means that this node will execute after the previous code output has finished

Projectile input is how it knows which projectile to spawn

Direction input is the direction the projectile will travel after spawning. This is a number from 0-360 which represents the direction in degrees with 0 facing right and increasing counterclockwise

x input is the x location the projectile will spawn at

y input is the y location the projectile will spawn at

## Output

Code output means that the connected node will execute after this node has finished

Instance output means that you can get a reference to the spawned projectile to modify later

# Number

<img width="228" height="65" alt="Number" src="https://github.com/user-attachments/assets/da2a6efb-7f5d-45ba-9ef2-c4abaa806b91" />

## Output

You put in a constant number, and it will output it to whichever node it's connected to

# Integer

<img width="236" height="63" alt="Integer" src="https://github.com/user-attachments/assets/bf68cf70-e78f-4e9b-ab18-cf2482f42a73" />

## Output

You put in a constant integer, and it will output it to whichever node it's connected to

# Projectile Data

<img width="449" height="138" alt="ProjectileData" src="https://github.com/user-attachments/assets/16063d17-a0c0-4fd5-9817-79c3daf448f7" />

## Input

Damage override will override the defined damage for the projectile with its number input

Duration override will override the defined duration for the projectile with its integer input

Hit cooldown override will override the defined hit cooldown for the projectile with its integer input

Hit limit override will override the defined hit limit for the projectile with its integer input

Hit range override will override the defined hit range for the projectile with its integer input

Projectile speed override will override the defined projectile speed for the projectile with its number input

## Output

By clicking on the blue box, you can select which projectile data the node will output. You can only choose projectile data if you've added that data in the projectile data menu