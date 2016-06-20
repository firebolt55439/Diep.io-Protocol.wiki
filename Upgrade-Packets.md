_Note: Please read the "Protocol" page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Parameter Upgrades
Whenever you perform an upgrade, the client sends the server a packet, which
is an array of the form `[3, X]`, where X is a unique number corresponding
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

# Tank Upgrades
When you perform a tank upgrade, the client sends the server an array of the 
form `[4, Y]`, where Y corresponds to a certain tank.

![Diep.io Tank Tree](http://vignette4.wikia.nocookie.net/diepio/images/0/0a/Lol.o.png/revision/latest/scale-to-width-down/670?cb=20160612003001)

We are still mapping out the Y-values, but the ones we know are as follows:

### Sniper Class (Incomplete)

1. ##### Level 15
 1. **Sniper:** `Y = 12`

2. ##### Level 30
 1. **Assassin:** ???

 2. **Overseer:** `Y = 22`

 3. **Hunter:** `Y = 38`

3. ##### Level 45
 1. **Ranger:** ???

 2. **Stalker:** ???

 3. **Overlord:** ???

 4. **Necromancer:** ???

 5. **Manager:** ???

### Twin Class (Incomplete)

1. ##### Level 15
 1. **Twin:** `Y = 2`

2. ##### Level 30
 1. **Quad Tank:** ???

 2. **Twin Flank:** ???

 3. **Triple Shot:** ???

3. ##### Level 45
 1. **Triplet:** ???

 2. **Penta Shot:** ???

 3. **Triple Twin:** ???

 4. **Octo Tank:** ???

### Machine Gun Class (Complete)

1. ##### Level 15
 1. **Machine Gun:** `Y = 14`

2. ##### Level 30
 1. **Destroyer:** `Y = 20`

 2. **Gunner:** `Y = 40`

3. ##### Level 45
 1. **Hybrid:** `Y = 50`

### Flank Guard Class (Incomplete)

1. ##### Level 15
 1. **Flank Guard:** `Y = 16`

2. ##### Level 30
 1. **Tri-Angle:** `Y = 18`

 2. **Quad Tank:** ???

 3. **Twin Flank:** ???

3. ##### Level 45
 1. **Triple Twin:** ???

 2. **Octo Tank:** ???

 3. **Booster:** ???

 4. **Fighter:** ???