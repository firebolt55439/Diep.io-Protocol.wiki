_Note: Please read the `Protocol` page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Parameter Upgrades
Whenever you perform an upgrade, the client sends the server a packet, which
is an array of the form `[3, X]`, where `X` is a unique number corresponding
to an upgrade parameter.

![Diep.io Upgradeable Parameters](http://i.imgur.com/i08BEoX.png)

The values of X and their corresponding upgrade parameters are as follows:

|`X`|Parameter Name|
| ----- | ------------ |
|`12`|Health Regen|
|`14`|Max Health|
|`08`|Body Damage|
|`10`|Bullet Speed|
|`04`|Bullet Penetration|
|`06`|Bullet Damage|
|`00`|Reload|
|`02`|Movement Speed|


# Tank Upgrades
When you perform a tank upgrade, the client sends the server an array of the 
form `[4, Y]`, where Y corresponds to a certain tank.

Click the image for full resolution.

[![Diep.io Tank Tree](https://cloud.githubusercontent.com/assets/20031853/17378751/416d19d2-598d-11e6-9475-1e8f7c0d7b75.jpg)](https://cloud.githubusercontent.com/assets/20031853/17378751/416d19d2-598d-11e6-9475-1e8f7c0d7b75.jpg)

All the Y-values and their corresponding tanks are as follows:
EDIT: Values have been shuffled by the game, so now these are incorrect.

### Sniper Class

1. **Level 15**
 1. **Sniper:** `Y = 12`

2. **Level 30**
 1. **Assassin:** `Y = 30`

 2. **Overseer:** `Y = 22`

 3. **Hunter:** `Y = 38`

 4. **Trapper:** `Y = 62`

3. **Level 45**
 1. **Ranger:** `Y = 44`

 2. **Stalker:** `Y = 42`

 3. **Overlord:** `Y = 24`

 4. **Necromancer:** `Y = 34`

 5. **Manager:** `Y = 52`

 6. **X Hunter:** `Y = 56`

 7. **Predator:** `Y = 60`

 8. **Gunner Trapper:** `Y = 64`

 9. **Overtrapper:** `Y = 66`

 10. **Mega Trapper:** `Y = 68`

 11. **Tri-Trapper:** `Y = 70`

### Twin Class

1. **Level 15**
 1. **Twin:** `Y = 2`

2. **Level 30**
 1. **Quad Tank:** `Y = 8`

 2. **Twin Flank:** `Y = 26`

 3. **Triple Shot:** `Y = 6`

3. **Level 45**
 1. **Triplet:** `Y = 4`

 2. **Penta Shot:** `Y = 28`

 3. **Triple Twin:** `Y = 36`

 4. **Octo Tank:** `Y = 10`

### Machine Gun Class

1. **Level 15**
 1. **Machine Gun:** `Y = 14`

2. **Level 30**
 1. **Destroyer:** `Y = 20`

 2. **Gunner:** `Y = 40`

3. **Level 45**
 1. **Hybrid:** `Y = 50`

 2. **Sprayer:** `Y = 58`

 3. **Auto Gunner** `Y = 78`

### Flank Guard Class

1. **Level 15**
 1. **Flank Guard:** `Y = 16`

2. **Level 30**
 1. **Tri-Angle:** `Y = 18`

 2. **Quad Tank:** `Y = 8`

 3. **Twin Flank:** `Y = 26`

 4. **Auto 3:** `Y = 82`

3. **Level 45**
 1. **Triple Twin:** `Y = 36`

 2. **Octo Tank:** `Y = 10`

 3. **Booster:** `Y = 46`

 4. **Fighter:** `Y = 48`

 5. **Auto 5:** `Y = 80`

### Smasher Class

1. **Level 30**
 1. **Smasher** `Y = 72`

2. **Level 45**
 1. **Mega Smasher** `Y = 74`

 2. **Landmine** `Y = 76`