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

# This Instance

<img width="130" height="49" alt="ThisInstance" src="https://github.com/user-attachments/assets/c676a729-e2de-42d1-b72c-ccadc16f8a66" />

## Output

Outputs the current instance for the node editor. For skills, this would be the player character. For projectiles, this would be the projectile itself

# Global Instance

<img width="136" height="51" alt="globalInstance" src="https://github.com/user-attachments/assets/1c1b5554-1653-4ea2-9afc-49bd73376ad4" />

## Output

Outputs the global instance. This lets you access various global variables

# Player Manager Instance

<img width="178" height="56" alt="playerManager" src="https://github.com/user-attachments/assets/026123f0-1752-4142-9aff-7167de3e5751" />

## Output

Outputs the player manager instance. This lets you access variables in the player manager

# Player Instance

<img width="123" height="51" alt="playerInstance" src="https://github.com/user-attachments/assets/7c66a301-5cf9-49a4-bccd-56ec36735194" />

## Output

Outputs the player instance. This lets you access variables in the player

# Get Variable

<img width="207" height="95" alt="GetVariable" src="https://github.com/user-attachments/assets/c4138cc5-3e75-4561-af22-bba7a4c7fddb" />

## Input

Instance input is the instance that you're getting the variable from

The blue box can be clicked to show a menu of various preset variable names to get. Custom RValue is used if you want to get a variable that's not in that menu.

(Custom RValue) String input is the name of the variable you're getting

## Output

(Custom RValue) RValue output is the result of getting the variable from the instance. RValues are a generic type and can store any of the other types.

# Set Variable

<img width="191" height="119" alt="SetVariable" src="https://github.com/user-attachments/assets/00e2dafd-c08d-4fe4-9175-cf2d21f1410f" />

## Input

Code input means that this node will execute after the previous code output has finished

Instance input means that it will set the variable to that instance

The blue box can be clicked to show a menu of various preset variable names to set. Custom RValue is used if you want to get a variable that's not in that menu.

(Custom RValue) RValue input is the value you're going to set to the instance

(Custom RValue) String input is the name of the variable you're setting

# Get Struct Variable

<img width="206" height="95" alt="GetStructVariable" src="https://github.com/user-attachments/assets/55fa1e2a-c31e-4d5b-9720-20c575ba6a8d" />

Similar to Get Variable except it takes in an RValue instead of an instance which is the struct you're trying to access.

# Set Struct Variable

<img width="195" height="128" alt="SetStructVariable" src="https://github.com/user-attachments/assets/998b2b44-6b9d-46e9-9d31-925bb082c275" />

Similar to Set Variable except it takes in an RValue instead of an instance which is the struct you're trying to set a variable to.

# Add

<img width="198" height="69" alt="Add" src="https://github.com/user-attachments/assets/b855a626-6b9a-44dd-aa4d-1ddb1d7feeb5" />

Outputs the first input number + the second input number

# Subtract

<img width="195" height="77" alt="Subtract" src="https://github.com/user-attachments/assets/58549d8d-9f7e-4cd1-b9a0-c9dfdfa44d5f" />

Outputs the first input number - the second input number

# Multiply

<img width="198" height="73" alt="Multiply" src="https://github.com/user-attachments/assets/6a3cdda1-ddbb-4a56-9bd3-f758fc964323" />

Outputs the first input number * the second input number

# Divide

<img width="204" height="70" alt="Divide" src="https://github.com/user-attachments/assets/a655a715-ee6c-4169-8bf3-90ef641704e8" />

Outputs the first input number / the second input number

# Integer Ceiling

<img width="210" height="46" alt="IntegerCeiling" src="https://github.com/user-attachments/assets/10b04668-3991-45dd-a038-277f504c64e7" />

Outputs the least integer not less than the input number

# Integer Floor

<img width="207" height="52" alt="IntegerFloor" src="https://github.com/user-attachments/assets/6c9731ba-448c-498c-891a-f3323cfd21c3" />

Outputs the largest integer not greater than the input number

# Integer Round

<img width="215" height="57" alt="IntegerRound" src="https://github.com/user-attachments/assets/c4ac0a12-8422-43c9-872a-28c690600f44" />

Outputs the nearest integer to the input number, rounding halfway cases away from zero

# Integer Add

<img width="212" height="66" alt="IntegerAdd" src="https://github.com/user-attachments/assets/0d52f488-6fd7-4021-8d8a-7bbea435db99" />

Outputs the first input integer + second input integer

# Integer Subtract

<img width="213" height="74" alt="IntegerSubtract" src="https://github.com/user-attachments/assets/d7ef76d6-ce06-4d9d-8b15-030cfcbdf247" />

Outputs the first input integer - second input integer

# Integer Multiply

<img width="212" height="68" alt="IntegerMultiply" src="https://github.com/user-attachments/assets/7d196580-9f28-4237-b238-4a73bf353c0a" />

Outputs the first input integer * second input integer

# Integer Divide

<img width="213" height="65" alt="IntegerDivide" src="https://github.com/user-attachments/assets/7df7a7ca-23ea-436f-b2e1-5cc0edea92be" />

Outputs the first input integer / second input integer. Note that this will be integer division and truncate the result

# Random

<img width="210" height="66" alt="Random" src="https://github.com/user-attachments/assets/4a3a1ed2-6f97-492b-9a3c-f5286265d7b5" />

Outputs a random number from the first input number (inclusive) to the second input number (exclusive)

# Integer Random

<img width="210" height="64" alt="IntegerRandom" src="https://github.com/user-attachments/assets/69bdb309-95f0-40df-9f46-6a35aec6f263" />

Outputs a random integer from the first input integer (inclusive) to the second input integer (inclusive)

# Modulus

<img width="209" height="63" alt="Modulus" src="https://github.com/user-attachments/assets/c805db1f-668d-4d87-9d88-af746427ef3c" />

Outputs the first input integer % second input integer. This is the remainder after integer division of the two input integers

# Square Root

<img width="202" height="49" alt="SquareRoot" src="https://github.com/user-attachments/assets/f5917d01-4793-47c8-aa44-c56ef4a35e46" />

Outputs the square root of the input number

# Logarithm

<img width="202" height="61" alt="Logarithm" src="https://github.com/user-attachments/assets/7b16959b-d2f6-420a-b52c-04b5c9194b8d" />

Outputs the logarithm of the first number with the second number as the base

# Sine

<img width="195" height="48" alt="Sine" src="https://github.com/user-attachments/assets/a431d6fa-f268-4587-b7b6-f96ebcfcd330" />

Outputs the sine of the input number

# Cosine

<img width="200" height="45" alt="Cosine" src="https://github.com/user-attachments/assets/096c083a-bdfe-405a-9719-b5e1ec0ccb4b" />

Outputs the cosine of the input number

# Tangent

<img width="195" height="49" alt="Tangent" src="https://github.com/user-attachments/assets/535e86fc-89f7-4b23-970d-26a35d3ad978" />

Outputs the tangent of the input number

# Point Direction

<img width="366" height="97" alt="PointDirection" src="https://github.com/user-attachments/assets/339b1218-31ab-442a-b19c-77dca46598f8" />

Outputs the direction from the source point to the target point

# Delay

<img width="170" height="68" alt="Delay" src="https://github.com/user-attachments/assets/aeddf039-dd56-4f50-bd3b-f86c5dd743ab" />

Queues up the code execution to resume after input integer amount of frames

# Boolean

<img width="138" height="51" alt="Boolean" src="https://github.com/user-attachments/assets/880c705e-7c1e-41af-a70a-bc83483c4a3c" />

Set to true/false to output that boolean

# If

<img width="224" height="61" alt="If" src="https://github.com/user-attachments/assets/1b413b3b-73c4-436f-addf-72fa81016cb3" />

If the input boolean is true, the If statement will execute code on the true output code branch. Otherwise it will execute code on the false output code branch

# Compare

<img width="209" height="90" alt="Compare" src="https://github.com/user-attachments/assets/590ed181-3e32-4eae-8546-cc54ea3e8d21" />

Takes in two input numbers and compares them based on the option chosen in the blue input box. Note: doing equality comparison may give inaccurate results due to rounding error.

# Integer Compare

<img width="206" height="86" alt="IntegerCompare" src="https://github.com/user-attachments/assets/c4e1c395-8983-4083-9fcb-f0f291255230" />

Takes in two input integers and compares them based on the option chosen in the blue input box

# While

<img width="251" height="62" alt="While" src="https://github.com/user-attachments/assets/8339d818-2a5d-4529-b4a5-53ccbb0063e7" />

If the input boolean is true when the code execution reaches the while loop, then it will run the code in the loop body output. When the code in the loop body output finishes, the code execution will go back to the while loop block and check the boolean again. This will repeat until the boolean is false, and the code execution will continue on the completed branch

# And

<img width="212" height="66" alt="And" src="https://github.com/user-attachments/assets/0ae34dc2-fbce-46f6-9135-dc1d750fbb78" />

Outputs true if the first input boolean and the second input boolean is true and false otherwise

# Or

<img width="209" height="69" alt="Or" src="https://github.com/user-attachments/assets/6b40b688-206e-4f8c-ba38-949a5ab444bb" />

Outputs true if either the first input boolean or second input boolean is true and false otherwise

# Not

<img width="216" height="48" alt="Not" src="https://github.com/user-attachments/assets/6ca162a2-8028-4187-aaf3-9e74c49fdeba" />

Outputs true if the input boolean is false and false otherwise

# Is RValue Defined

<img width="207" height="50" alt="IsRValueDefined" src="https://github.com/user-attachments/assets/3816acd8-4b23-492c-a484-6916d5c23200" />

Outputs true if the input RValue isn't undefined and false otherwise

# Ternary Operator

<img width="203" height="106" alt="TernaryOperator" src="https://github.com/user-attachments/assets/32debeff-3b4b-46e0-b23d-713a830ec72b" />

If the boolean is true, then the ternary operator will output the value in the true input. Otherwise, it will output the value in the false input

# Merge Code Flow

<img width="189" height="66" alt="MergeCodeFLow" src="https://github.com/user-attachments/assets/2e976ca0-ff35-4a2d-94b7-7330d83af63c" />

Takes two input code flows and merges them into one output. Useful for when you have branching code flows from if/while nodes and need to merge them together to run the same code

# String

<img width="232" height="55" alt="String" src="https://github.com/user-attachments/assets/1f986604-55e0-4d4d-a985-45a0286f3d04" />

Outputs the string typed into the input box

# Print

<img width="195" height="68" alt="Print" src="https://github.com/user-attachments/assets/09bbd0f7-f03d-42b9-b3ee-a08eb00312f2" />

Prints the input string to the console. Useful for debugging

# Type Cast

<img width="216" height="71" alt="Typecast" src="https://github.com/user-attachments/assets/89a837b5-b5f2-4060-867b-49d699bc89ce" />

Typecasts the input variable into the output variable type. Useful for converting the value stored in the RValue into the correct type

# Append String

<img width="202" height="64" alt="AppendString" src="https://github.com/user-attachments/assets/6523a378-4e83-4ea6-b39f-5f132bb2221e" />

Outputs a string with the second input string appended after the first input string

# Asset Get Index

<img width="205" height="52" alt="AssetGetIndex" src="https://github.com/user-attachments/assets/ada96ea9-a9fe-4c44-8a8e-0990876e0701" />

Gets the Gamemaker index of the asset name from the input string. Useful if you want to get the sprite index to set for a projectile

# Apply Buff

<img width="389" height="105" alt="ApplyBuff" src="https://github.com/user-attachments/assets/69e5ec89-39fa-49d1-a246-9e12a92ff2c6" />

## Input

Code input means that this node will execute after the previous code output has finished

Buff input is how it knows which buff to apply

Stacks input is how many stacks of the buff it will apply

Timer input is how long the buff will last

# Buff Data

<img width="405" height="51" alt="BuffData" src="https://github.com/user-attachments/assets/384def02-934a-420a-8cd6-6d8493b1f4d7" />

## Input

Max Stacks Override input will set the max stacks of the buff data to be the input integer

## Output

By clicking on the blue box, you can select which buff data the node will output. You can only choose buff data if you've added that data in the buff data menu

# Collision Circle List

<img width="210" height="134" alt="CollisionCircleList" src="https://github.com/user-attachments/assets/90f31eb3-a25d-4bda-80ca-db49ed36524b" />

## Input

X input is the x coordinate of where the circle starts

Y input is the y coordinate of where the circle starts

Radius input is the radius of the circle

Object Index input is the Gamemaker Object Index that the collision circle will include. You can get this from the Asset Get Index node

If Ordered input is true, then the output list will be ordered with the closest result first

DS List input will have the results of the collision set in this list

## Output

DS List output will contain all of the instances that are within radius of the x,y coordinate specified that match the object index

# DS List Create

<img width="124" height="50" alt="DSListCreate" src="https://github.com/user-attachments/assets/74def3c2-f249-484f-b297-2f050c530c79" />

Creates a new list

# DS List Get

<img width="205" height="70" alt="DSListGet" src="https://github.com/user-attachments/assets/f4803cff-9094-4bdf-8eed-e4c2bf37258b" />

Gets an element from the input DS List at the input integer index

# DS List Size

<img width="214" height="51" alt="DSListSize" src="https://github.com/user-attachments/assets/3dc0c6ab-918b-4e15-bf8c-6b732bade0c0" />

Gets the size of the input DS List

# DS List Clear

<img width="192" height="69" alt="DSListClear" src="https://github.com/user-attachments/assets/b4b6bd22-b600-45fa-81da-f7255c5a39ea" />

Clears the input DS List

# DS List Destroy

<img width="195" height="69" alt="DSListDestroy" src="https://github.com/user-attachments/assets/6a2bdee1-97ca-4a18-8fcf-1d77a16e2190" />

Destroys the input DS List. Note: You shouldn't use the input list after destroying it because that would cause undefined behavior. Create a new one instead

# DS Map Get

<img width="202" height="69" alt="DSMapGet" src="https://github.com/user-attachments/assets/732f3839-9555-40c1-ae9c-6a27cb2651e1" />

Gets the value assigned to the input key from the input DS Map

# DS Map Keys To Array

<img width="200" height="44" alt="DSMapKeysToArray" src="https://github.com/user-attachments/assets/053ba27f-9716-4869-acf7-b0084042d430" />

Puts all the keys in the input DS Map into the output array

# Array Create

<img width="109" height="49" alt="ArrayCreate" src="https://github.com/user-attachments/assets/0cf09956-2bf9-4843-912e-d72f52208d1a" />

Creates a new array

# Array Get

<img width="204" height="67" alt="ArrayGet" src="https://github.com/user-attachments/assets/5b823cd5-9235-4cab-b9f3-7ca3554650a8" />

Gets the element at integer input index for the input array

# Array Length

<img width="205" height="46" alt="ArrayLength" src="https://github.com/user-attachments/assets/f7642b20-a065-4d31-8b20-068d557c21a0" />

Gets the length of the input array

# Array Push

<img width="190" height="111" alt="ArrayPush" src="https://github.com/user-attachments/assets/2bd325fc-99d3-4b50-a387-5e32cb835ff5" />

Pushes the input element into the end of the input array

# Set Debug Level

<img width="189" height="68" alt="SetDebugLevel" src="https://github.com/user-attachments/assets/8ab21859-aca0-42cb-8758-8877c09f2677" />

Outputs debug information to the console if the input debug level is greater than 0

# Sound Data

<img width="139" height="55" alt="SoundData" src="https://github.com/user-attachments/assets/3c348ccb-e12e-43cb-847c-7c96b2875c46" />

By clicking on the blue box, you can select which sound data the node will output. You can only choose sound data if you've added that data in the sound data menu

# Play Sound

<img width="289" height="94" alt="PlaySound" src="https://github.com/user-attachments/assets/4bf551f1-bd9b-4bbb-9a38-78d8d8cb3dc9" />

Plays the input sound

# Cache Variable

<img width="303" height="130" alt="CacheVariable" src="https://github.com/user-attachments/assets/661234cc-e712-475a-a38c-694e6625d99c" />

Caches the input variable. This means that it will always output that variable until it receives a flush cache input. This is useful for saving data and optimizing your code by not constantly running the same code to get the same value

# Flush Cache

<img width="246" height="103" alt="FlushCache" src="https://github.com/user-attachments/assets/1586e66e-bccc-4374-93df-64518c5c1c86" />

Used to flush a cache. Will only flush a cache when the code flow runs the node. This means that the cache will try to get a new variable when it runs again

# Merge Flush


<img width="390" height="92" alt="MergeFlush" src="https://github.com/user-attachments/assets/e0ee11f4-14f9-4dc6-902c-da4f41e678f2" />

Used to merge flush caches. Useful if you want multiple different flush caches to flush a cache variable.
