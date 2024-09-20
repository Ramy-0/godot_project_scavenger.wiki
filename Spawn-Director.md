## Introduction
The spawn director is responsible for spawning the enemies in the map as the game progresses.
For more information about the enemies refer to [[Enemies]]
___
## Enemy Price and Weight
Each enemy has 2 constants that are important to the director, its price and its weight
### Price
Price is the amount of credits that will be deduced from the director budget to spawn the enemy, lower price means that the director can spawn more of it.
### Weight
Weight is the chance of the enemy being chosen to spawn, lower number means lower chance to spawn.
___
## Director States
The director has 2 main states:
	1. Save State
	2. Assault State
		i. Wait State
		ii. Spawn State
In the Save State, the director does nothing, it simply waits until it saved enough credits to start an assault
In the Assault State, the director spawns enemies periodically in forms of waves, at the start of each assault the director assign a number of waves and an amount of credit for each to use, then it starts the waves one after the other with a wait period between each one.
## Spawning the Enemies
%% TBD %%
