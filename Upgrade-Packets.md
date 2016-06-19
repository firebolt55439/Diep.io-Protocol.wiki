_Note: Please read the "Protocol" page to familiarize yourself with the client-to-server_
_protocol before reading this page._
# Upgrade Mechanism
Whenever you perform an upgrade, the client sends the server 2 packets:

1. The first packet is an array of the form [3, X], where X is the first index.
2. The second packet is an array of the form [3, Y], where Y is the second index corresponding to an upgrade.

Each unique combination of the two numbers X and Y appears to map to a
separate upgrade parameter.

1. Health Regen: X=0 and Y=12.

1. (still working on mapping the rest!)