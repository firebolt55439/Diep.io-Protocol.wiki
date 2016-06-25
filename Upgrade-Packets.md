_Note: Please read the `Protocol` page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Parameter Upgrades
Whenever you perform an upgrade, the client sends the server a packet, which
is an array of the form `[3, X]`, where `X` is a unique number corresponding
to an upgrade parameter.

![Diep.io Upgradeable Parameters](http://i.imgur.com/i08BEoX.png)

The values of X and their corresponding upgrade parameters are as follows:

1. **Health Regen:** `X = 14`

2. **Max Health:** `X = 12`

3. **Body Damage:** `X = 10`

4. **Bullet Speed:** `X = 8`

5. **Bullet Penetration:** `X = 6`

6. **Bullet Damage:** `X = 4`

7. **Reload:** `X = 2`

8. **Movement Speed:** `X = 0`

|`X`|Parameter Name|
| ----- | ------------ |
|`14`|Health Regen|
|`12`|Max Health|
|`10`|Body Damage|
|`08`|Bullet Speed|
|`06`|Bullet Penetration|
|`04`|Bullet Damage|
|`02`|Reload|
|`00`|Movement Speed|


# Tank Upgrades
When you perform a tank upgrade, the client sends the server an array of the 
form `[4, Y]`, where Y corresponds to a certain tank.

![Diep.io Tank Tree](https://cloud.githubusercontent.com/assets/20031853/16213112/f6f5841e-371a-11e6-87cd-89ece1dbca6a.png)

All the Y-values and their corresponding tanks are as follows:

### Sniper Class

1. ##### Level 15
 1. **Sniper:** `Y = 12`

2. ##### Level 30
 1. **Assassin:** `Y = 30`

 2. **Overseer:** `Y = 22`

 3. **Hunter:** `Y = 38`

3. ##### Level 45
 1. **Ranger:** `Y = 44`

 2. **Stalker:** `Y = 42`

 3. **Overlord:** `Y = 24`

 4. **Necromancer:** `Y = 34`

 5. **Manager:** `Y = 52`

### Twin Class

1. ##### Level 15
 1. **Twin:** `Y = 2`

2. ##### Level 30
 1. **Quad Tank:** `Y = 8`

 2. **Twin Flank:** `Y = 26`

 3. **Triple Shot:** `Y = 6`

3. ##### Level 45
 1. **Triplet:** `Y = 4`

 2. **Penta Shot:** `Y = 28`

 3. **Triple Twin:** `Y = 36`

 4. **Octo Tank:** `Y = 10`

### Machine Gun Class

1. ##### Level 15
 1. **Machine Gun:** `Y = 14`

2. ##### Level 30
 1. **Destroyer:** `Y = 20`

 2. **Gunner:** `Y = 40`

3. ##### Level 45
 1. **Hybrid:** `Y = 50`

### Flank Guard Class

1. ##### Level 15
 1. **Flank Guard:** `Y = 16`

2. ##### Level 30
 1. **Tri-Angle:** `Y = 18`

 2. **Quad Tank:** `Y = 8`

 3. **Twin Flank:** `Y = 26`

3. ##### Level 45
 1. **Triple Twin:** `Y = 36`

 2. **Octo Tank:** `Y = 10`

 3. **Booster:** `Y = 46`

 4. **Fighter:** `Y = 48`