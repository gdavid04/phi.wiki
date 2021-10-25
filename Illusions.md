## Shadow
### Trick: Shadow
Casts a shadow over the target point

stat | value
--- | ---
potency | duration / 2
cost | 40

### Trick: Shadow Sequence
Casts a shadow over the target line

stat | value
--- | ---
potency | count * duration / 2
cost | 20 + 20 * count

## Marker
Marker related pieces have double the range of other pieces
### Trick: Conjure Marker
Conjures a marker visible through walls to the caster and spells

stat | value
--- | ---
potency | max(1, duration / 5)
cost | max(1, duration / 20)

### Trick: Move Marker
Moves a marker conjured by the caster

stat | value
--- | ---
potency | 1
cost | 0

### Selector: Nearby Markers