### Trick: Psion Wave
Creates a wave of psions that stuns magicians it hits

parameter | range
--- | ---
speed | [1;Inf[
frequency | [1;Inf[
distance | [1;32]

stat | value
--- | ---
potency | speed * frequency^1.2 * distance
cost | speed * frequency^1.2 * distance

### Trick: Psi Transfer
Compresses psi into a projectile that recharges Magic Processing Units it hits

stat | value
--- | ---
potency | power
cost | power / 0.98 (efficiency)