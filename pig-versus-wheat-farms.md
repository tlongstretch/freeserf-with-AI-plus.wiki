Assuming Freeserf core game uses the same rates as the original Settlers1/SerfCity game (I haven't verified but it looks correct):

NOTE - just did some testing comparing original settlers game to Freeserf:
* the *original game* is bugged, pig farms only ever consume a single wheat resource.  They will store four wheat, and use one, but then never use any more.  Freeserf authentically replicates this bug.
* in the original game a new pig farm starts with one pig, but in Freeserf it does not start with one.  The code appears intended to grant one pig but none appears when playing the game.  I will fix this in my version.  Also, I want to make the farmer start with *two* pigs so breeding makes more sense... and makes the pig farm slightly better

Wheat farm pros:
* very high output
* no input
* miller and baker require no tools

Wheat farm cons:
* requires a lot of space for fields
* requires two extra buildings to produce food for miners (Miller + Baker)

Pig farm pros:
* the pigs are adorable
* no extra space required outside the farm
* requires only one extra building to produce food for miners (Butcher)

Pig farm cons:
* pigs require wheat input
* low output
* butcher requires tool (Cleaver)


The result of this is that wheat+miller+baker is much better than pig farms, mainly because wheat farms produce at least 2x the output as pig farms and because even with pig farms you still need wheat farms anyway to supply the pigs.  Wheat farms are so much better there is no good reason to ever use pig farms and butchers, which is boring.  

I have added an option to make pigs not require any grain input.  They are still inferior to wheat farms because wheat produces twice as much output, but it makes them a bit more even when there is little space for wheat.  

The AI will be programmed to use pig farms if this option is set, and not use them if it is not set.

If this option is toggled on/off in the the middle of a game everything should work as expected: pig farms will start requesting & requiring grain (or stop, but keep what they have in inventory and stop consuming it)