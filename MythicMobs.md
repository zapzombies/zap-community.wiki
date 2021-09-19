This page will document all custom MythicMobs features that we add. General documentation for MythicMobs can be found [here](https://mythicmobs.net/manual/doku.php).

Time units, unless specified otherwise, are measured in ticks. One tick is equal to 1/20 of a second in real time, if the server is running at optimal speed (TPS). Distances, unless specified otherwise, are measured in squared blocks. To convert squared to non-squared units, take the square root of the value. 

# Custom AI Goals

## Goal categories

Goal categories define sets of shared parameters. They cannot be applied to mobs directly, but are used here to avoid duplicating parameter descriptions. 

### **`Player Targeting`**

"Player Targeting" goals target living players in the current Zombies game. All goals that inherit from this use the following parameter(s): 

* **retargetInterval** (integer): The number of ticks between each attempt to target a closer player. **Default**: 20

***

### **`Deviating`** (inherits `Player Targeting`)

"Deviating" goals are goals which allow mobs to stop pathfinding a certain distance from the target. 

* **targetDeviationSquared** (double): The distance away from the target the mob will attempt to navigate to. The mob may not attempt to move closer than this distance, unless `requiresSight` is `true` and the mob has no LoS (line of sight) to the target. **Default**: 0.0

* **requiresSight** (boolean): Whether or not LoS (line of sight) checks are performed (see `targetDeviationSquared`). Regardless if this is set to true or not, when `targetDeviationSquared` is less than 1, no LoS checks will be performed. **Default**: true

***

### **`Ranged`** (inherits `Deviating`)

The `Ranged` category applies to goals which incorporate ranged attacks. Goals of this type can only be applied to mobs which are capable of making ranged attacks (including but not limited to witches and skeletons). 

* **shootInterval** (int): The base number of ticks between attempts to make some sort of ranged attack. The observed value may be longer than this number, because some goals enforce additional cooldowns on making ranged attacks. **Default**: 20

* **shootRangeSquared** (double): The maximum distance away from the target the mob may be in order to attempt a ranged attack. **Default**: 225.0

## Concrete goals

These are all named goals you may apply to actual mobs.

### **`zombiesBreakWindow`**

Causes zombies to escape a window before attacking players, if a window is present. 

* **breakInterval** (integer): The number of ticks between each attempt made to break a window. **Default**: 20 

* **breakCount** (integer): The number of window blocks broken per successful break attempt. **Default**: 1

* **breakReachSquared** (double): The distance away this entity must be from the center of a window in order to successfully damage it. **Default**: 9.0

***

### **`zombiesMeleeAttack`** (inherits `Deviating`)

Basic melee attack, similar to that of a vanilla zombie but with unlimited range. 

* **attackInterval** (integer): The number of ticks between attacks. **Default**: 10

* **attackReachSquared** (integer): The squared number of blocks away from the target the mob must be in order to land attacks. **Default**: 2

***

### **`zombiesProjectileShoot`** (inherits `Ranged`)

This goal is functionally the same as is used by vanilla pre-1.9 skeletons and witches. It has no parameters not inherited from `Ranged`. 

### **`zombiesStrafeBowShoot`** (inherits `Ranged`)

This goal is equivalent to 1.9+ skeleton AI (incorporates strafing and bow drawback animation). It need not be only applied to skeletons, at least in theory; but it still must only be applied to entities which are capable of making ranged attacks. Like `zombiesProjectileShoot`, it currently has no parameters of its own, but some may be added in the future.

# Custom Mechanics

All custom MythicMobs mechanics are implemented as skills.

## Goal categories

Goal categories define shared conditions for the successful execution of skills. Currently, categories do not define shared parameters, although this may change in the future.

### **`Zombies Arena Skill`**

All arena skills will only execute successfully if the game has started.

***

### **`Zombies Player Skill`** (inherits `Zombies Arena Skill`)

All player skills will only execute successfully if the caster has a valid Zombies player as an AI target, in addition to any conditions imposed by `Zombies Arena Skill`. All MythicMobs targeting functionality is ignored, unless the skill explicitly declares it may target other players or entities. 

***

## Concrete mechanics

These are all named mechanics you may apply to mobs, as skills.

### **`zombiesArrowBarrage`**

Shoots a predefined number of arrows at the target. If the mob is already in the process of shooting a barrage when this skill is triggered, the more recent skill execution will not execute.

* **arrowCount** (integer): The number of arrows in total that will be shot when the skill executes. **Default**: 10

* **velocity** (double): The speed at which the arrows are fired. **Default**: 1.0

* **onFireDuration** (int): The number of ticks for which the arrow will be on fire. **Default**: 0

* **fireInterval** (int): The number of ticks between each arrow is fired. The minimum interval is 0 (an arrow every tick). **Default**: 5

* **arrowLifetime** (int): The number of ticks it takes for the fired arrows to despawn. **Default**: 100

***

### **`zombiesCobweb`**

Spawns a cobweb at the target's location. Line of sight is required.

* **cobwebLifetime** (int): The number of ticks the cobweb will exist. **Default**: 40

* **rangeSquared** (double): The maximum distance away from the target the caster must be in order to execute the skill. **Default**: 225

***

### **`shootSkullMechanic`**

Shoots a Wither skull at the current target.

* **speed** (double): The speed (multiplies the unit velocity vector). **Default**: 1.0

* **effectDuration** (int): The duration of the wither effect, in ticks. **Default**: 60

* **effectAmplifier** (int): The amplifier of the wither effect. **Default**: 1

* **isCharged** (boolean): If the skull is charged or not. **Default**: false

***

### **WIP**, more documentation will be added eventually

