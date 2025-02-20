# Combat

This explain combat mechanic used in this project. It can be different from original game (I don't know what mechanic used in original game).

## Stats

Each unit have this stats:

- `Armor`: remove this amount from each damage taken. If result this substraction is `0`, then there is a 50% chance make it to `1`.
- `Damage`: damage depends on weapon rather that unit. It is value of hits taken on each shoot.

## Shooting

Each shoot target map tile not unit. If unit or building is placed on that tile, it as hitted.