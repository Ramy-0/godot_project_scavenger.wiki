## Introduction
The chest director is responsible for adding the chests in the map.
It is called once in the start of the map i.e. it only has a **ready** function.

## Chests
There are 2 types of chests that can be spawned; the mechanical chest and the digital chest.
The mechanical chest is opened by the player staying near it for a period of time, the digital chest is opened by the player paying money.
___
## Spawning The Chests
To add the chest to the world, the director
	1. make and instance of the chest
	2. initiate the chest instance
	3. add the chest to the world 
To make sure that the chests spawn correctly under the world and not as orphans; use *call_deferred("add_child", chest)* instead of *add_child(chest)*.
%% for some reason it doesn't work otherwise %%
___

