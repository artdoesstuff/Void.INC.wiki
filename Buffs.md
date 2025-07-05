## Types of Buffs
As of **[v1.2.5-Beta](https://github.com/artisdoingstuff/Bubble-Incremental/releases/tag/v1.2.5-beta)**, Bubble Incremental has 4 types of Buffs, and these are:
* [Additive](#additive-buffs)
* [Multiplicative](#multiplicative-buffs)
* [Event](#event-buffs)
* And [Special](#special-buffs)

### Additive Buffs
Additive Buffs are Buffs that directly add onto your [[Bubbles]].

### Multiplicative Buffs
Multiplicate Buffs are Buffs that multiply your current [Bubbles per Second](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Bubbles#bubbles-per-second) or BPS.

### Event Buffs
Event Buffs are Buffs that are usually triggered by another Buff, they can either add onto your [[Bubbles]] or multiply your current [Bubbles per Second](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Bubbles#bubbles-per-second), along with doing other stuff special to that Buff.

### Special Buffs
Special Buffs are... well, special! These only appear during a specific moment, an example of a Special Buff would be the [Weather Cycle](#weather-cycle).

* _Do note that some "Buffs" can also be "Debuffs"_

## Bubble Buffs
So, now that you know the existing Buff Types, here's the list of the currently existing Buffs, starting with Bubbles:

### Bubble
Buff Type: Multiplicative<br>
Effect: x2 Multiplier<br>
Duration: 30 Seconds<br>
Rarity: 60%

### Golden Bubble
Buff Type: Multiplicative<br>
Effect: x4 Multiplier<br>
Duration: 20 Seconds<br>
Rarity: 22%

### Golden Bubble
Buff Type: Additive<br>
Effect: 10^log10(Bubbles - 2) * (1 to 4) Bubbles added<br>
Duration: Instant<br>
Rarity: 8.0%

### Bubble Chaos
Buff Type: Event<br>
Effect: x0.6 Multiplier; Spawns Additive Bubbles across your screen<br>
Duration: 14 Seconds<br>
Rarity: 1.0%

### Bubble Frenzy
Buff Type: Event<br>
Effect: x1.5 Multiplier; Spawns Additive Bubbles across your screen<br>
Duration: 20 Seconds<br>
Rarity: 5.0%

### Bubble Mayhem
Buff Type: Event<br>
Effect: x0.9 Multiplier; Spawns Additive Bubbles across your screen<br>
Duration: 20 Seconds<br>
Rarity: 2.0%

### Shooting Bubble Star
Buff Type: Event<br>
Effect: x5 Multiplier; Spawns an Additive Shooting Bubble Star that goes across your screen in an arc<br>
Duration: 10 Seconds<br>
Rarity: 2.0%

## Weather Cycle
Moving on, there also is a Weather System which cycles through 4 different Weathers throughout your playthrough.

### Bubbly Rain
Buff Type: Special<br>
Effect: x1.2 Multiplier<br>
Duration: 60-120 Seconds

### Soapy Shower
Buff Type: Special<br>
Effect: x1.1 Multiplier<br>
Duration: 60-120 Seconds

### Clear Skies
Buff Type: Special<br>
Effect: Default<br>
Duration: 60-120 Seconds

### Foamy Fog
Buff Type: Special<br>
Effect: x0.9 Multiplier; Buffs take twice as long to spawn<br>
Duration: 60-120 Seconds

## Other Buffs
These are Buffs that occur randomly throughout your playthrough, or rather, occur unpredictably

### Bubble Tax
Buff Type: Special<br>
Effect: All costs are raised by 25%<br>
Duration: 100 Seconds

### Bubble Sale
Buff Type: Special<br>
Effect: All costs are decreased by 10%<br>
Duration: 20 Seconds

### Buff Spawn Rate (Debuff)
Buff Type: Special<br>
Effect: Buffs take twice as long to spawn<br>
Duration: 120 Seconds