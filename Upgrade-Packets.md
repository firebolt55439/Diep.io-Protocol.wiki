_Note: Please read the "Protocol" page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Upgrade Mechanism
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