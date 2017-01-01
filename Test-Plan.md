#Test (Running the game with the module)(1)
1. Fetch the module using gradlew fetchModuleSmithing
2. Run the game via gradlew game
3. Make sure that only the Smithing module is activated
4. Verify that the game has started and is running
5. Check for errors in the Console


##Test (Station check)(1)
1. Select the BasicSmithingStation/StandardSmithingStation
2. Right click to check if it opens

###Test (Coal/Charcoal check)(2)
1. Select the Coal and place it in the slot
2. Check to see if the Station is Working
3. Repeat step 1 and 2 with Charcoal

####Test (Heat dissipation check for Coal/Charcoal) (2)
1. Place coal in the station
2. Wait till it's consumed (Should take a while)
3. Repeat 5 time with different items inside it
4. Repeat step 1 2 and 3 with Charcoal

#####Test (Making bars)(3)
1. Place two pieces of Copper nuggets into the station
2. Use a hammer too
3. Place a Charcoal/coal for heat
4. Copper Bar should be made/ Verify correct bar is made
5. Repeat 1 2 3 and 4 with Tin and Bronze nuggets