# Introduction
Enemy simple is as the name suggests a simple enemy, it is not made to be modular or scalable, it is made to be done in a minimal viable product state, and to serve as a future reference when I need to make a more modular enemies.

# Parts
## Scene Overview
* Enemy Simple
	* Collision Box
	* Hit Box
		* Collision Shape
	* Hurt Box
		* Collision Shape
	* Sprite
	* State Chart
		* Root
			* Idle State
				* Idle 2 Chase Transition
			* Chasing State
				* Chase 2 Attack Transition
			* Attacking State
				* Attack 2 Chase Transition
	* Chase Area
		* Collision Shape
	* Attack Area
		* Collision Shape
	* Navigation Agent
	* Attack Pre Timer
	* Attack Post Timer
	* Health Bar

## Explanation
### Enemy Simple
This the parent node, it *inherits Character Body 2D* and hold the code of **everything**.
It has the collision layer *Enemy* and collision masks *World* , *Player* , *Enemy* , and *Bullets*. While It doesn't need the mask *Bullet*, I wanted to keep it in just in case. And finally it is in the group *Enemy*.
### Collision Box
This is a simple collision shape that acts as the physical body of the enemy, thus allowing it to interact with the world.
It it in the *Collision Box* group - for no reason. 
### Hit Box
The hitbox is an *Area* that is disabled by default, and only get enable for a fraction of a second when the enemy attacks to hut the player if caught in it.
It has no collision layer and the collision mask of *Player* only, and is in the group *Hit Box*.
### Hurt Box
The hurtbox is an *Area* that is slightly larger than the collision box, to give the player more leniency to the player aim.
It has no collision layer and the collision mask of *Bullet* only, and is in the group *Hurt Box*.
### State Chart
The state chart is the brain of the enemy, it is responsible for telling it when to chance and when to attack.
It has one compound state *Root*, which in turn has 3 atomic states; *Idle State*, *Chasing State*, and *Attacking State*, these 3 states each has one transition; *Idle 2 Chase Transition*, *Chase 2 Attack Transition*, and *Attack 2 Chase Transition* respectively.
### Chase Area
It is responsible for sending the event *player in sight* to the state chart.
### Attack Area
It is responsible for sending the event *player in attack range* to the state chart.