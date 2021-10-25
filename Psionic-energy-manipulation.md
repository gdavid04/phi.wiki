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