Modifiers are used in [[Attachments]] to modify the stats of the affected weapon. Arguments here take advantage of 
the [DoubleModifier](#DoubleModifier) and the [IntModifier](#IntModifier). When using `Mechanics`, you can replace
the config key with `Replace_Mechanics` to override all previous mechanics. If you use `Mechanics`, the 
mechanics will be *added* to the previous list of mechanics. 

## DoubleModifier
We use the double modifier to modify the existing value *without* needing to replace it. Uses the
format `<Operation> <decimal>`. This is different than the `IntModifier` because it allows decimals. 

Here are valid operations:
  * `ADD` -> Adds the decimal to the **existing value**
  * `MULTIPLY` -> Multiplies the **existing value** by the decimal
  * `SET` -> Replaces the **existing value** with the decimal

## IntModifier
We use the double modifier to modify the existing value *without* needing to replace it. Uses the
format `<Operation> <integer>`. This differs from the `DoubleModifier` because it does not allow decimals. 

Here are valid operations:
  * `ADD` -> Adds the integer to the **existing value**
  * `MULTIPLY` -> Multiplies the **existing value** by the integer
  * `SET` -> Replaces the **existing value** with the integer


## Modifier
```yaml
Modifier:
  Damage_Modifier:
    Damage: <DoubleModifier>
    Explosion_Damage: <DoubleModifier>
    Fire_Ticks: <IntModifier>
    Armor_Damage: <IntModifier>
    Damage_Dropoff:  
      - distance damage
    Mechanics: <Mechanics>  # You can use Replace_Mechanics instead

  Reload_Modifier:
    Magazine_Size: IntModifier
    Ammo_Per_Reload: IntModifier
    Reload_Duration: IntModifier
    Shoot_Delay_After_Reload: IntModifier
    Mechanics: <Mechanics>  # You can use Replace_Mechanics instead
    # TODO work out ammo stuff

  Scope_Modifier:
    Zoom_Amount: <DoubleModifier>
    Night_Vision: <true/false>
    Zoom_Stacking: 
      - <DoubleModifier>
      - <DoubleModifie>r
    Mechanics: <Mechanics>  # You can use Replace_Mechanics instead

  Replace_Projectile: <Projectile>  # completely override projectile 
  Replace_Explosion: <Explosion>  # completely override explosion
```