_Note: Please read the "Protocol" page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Parameter Upgrades
Whenever you perform an upgrade, the client sends the server a packet, which
is an array of the form `[3, X]`, where X is a unique number corresponding
to an upgrade parameter.

The values of X and their corresponding upgrade parameters are as follows:

1. Health Regen: `X = 14`

2. Max Health: `X = 12`

3. Body Damage: `X = 10`

4. Bullet Speed: `X = 8`

5. Bullet Penetration: `X = 6`

6. Bullet Damage: `X = 4`

7. Reload: `X = 2`

8. Movement Speed: `X = 0`

# Tank Upgrades
When you perform a tank upgrade, the client sends the server an array of the 
form `[4, Y]`, where Y corresponds to a certain tank.

We are still mapping out the Y-values, but the ones we know are as follows:

1. Sniper Class
 1. Level 15
  i. Sniper: `Y = 12`
 2. Level 30
  a. Overseer: `Y = 22`
  b. Hunter: `Y = 38`
 3. Level 45

2. Twin Class
 1. Twin: `Y = 2`

3. Machine Gun Class
 1. Machine Gun: `Y = 14`
 2. Destroyer: `Y = 20`

 3. Hybrid: `Y = 50`

 4. Gunner: `Y = 40`

4. Flank Guard Class
 1. Flank Guard: `Y = 16`

 2. Tri-Angle: `Y = 18`

5. (More tanks to come!)