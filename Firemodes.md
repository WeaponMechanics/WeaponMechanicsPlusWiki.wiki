Similar to [selective fire](), this allows you to **COMPLETELY SWITCH** 
the held weapon on a trigger. This means you have to set up an entirely new weapon in config. Possible use cases:
1. Switching between spells on a magic wand
2. Using multiple grenade types in 1 ammo (Gas grenade, highexplosive, etc.)
3. Customizing recoil/damage/whatever per full-auto, burst, and semi-auto

> **Note**: You will have to create a "list" of weapons, where each weapon "points" towards to the next weapon in the fire_mode.
> for programmers, this is a [circularly linked list](https://www.geeksforgeeks.org/circular-linked-list/). For non-developers, 
> please refer to the [example below](Firemodes#Example) before asking for support in discord.

```yaml
    Fire_Mode:
      Trigger: <Trigger>
      Next_Mode: <Weapon Title>
      Mechanics: <Mechanics>
```
#### `Trigger`
The [trigger](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#Trigger) to cause the firemode switch. I recommend using
`SWAP_HANDS`, as it is usually intuitive for players.

#### `Next_Mode`
The next weapon in the list. Whichever weapon title you put here.

#### `Mechanics`
The [Mechanics](https://github.com/WeaponMechanics/MechanicsMain/wiki/Mechanics) to play when switching to the next fire mode. 


## Example
Let's look at some example config for a magic spell. We will have 3 spells, `fireball`, `heal`, and `laser`.
For simplicity, these configs will be missing the required Shoot section, since it is just an example for fire modes.

```yaml
fireball:
  Info:
    Fire_Mode:
      Trigger:
        Main_Hand: SWAP_HANDS
        Off_Hand: SWAP_HANDS
      Next_Mode: heal  # This is the weapon title of the next weapon in the firemode

heal:
  Info:
    Fire_Mode:
      Trigger:
        Main_Hand: SWAP_HANDS
        Off_Hand: SWAP_HANDS
      Next_Mode: laser  # This is the weapon title of the next weapon in the firemode

laser:
  Info:
    Fire_Mode:
      Trigger:
        Main_Hand: SWAP_HANDS
        Off_Hand: SWAP_HANDS
      Next_Mode: fireball  # The last weapon in the list should circle back to the beginning 
```

> Wait...  Doesn't this mean I can have a weapon switch to a weapon with a firemode?

Yes! Though I don't see why you would want that... Maybe a taser with a drive stun that
cannot go back to a taser gun? Either way, if you are having issues, 90% of the time it is
because you forgot to make the circle of `Fire_Mode`. 