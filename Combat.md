# General

This explain combat mechanic used in this project. It can be different from original game (I don't know what mechanic used in original game).

# Stats

Each unit have this stats:

- `Armor`: remove this amount from each damage taken. If result is `0` there is a 50% chance transform it to `1`.
- `Damage`: damage depends on weapon rather that unit. It is value of hits taken on each shoot.

# Shooting

Each shoot target map tile not unit. If unit or building is placed on that tile, it take damage.
Some unit can shoot more that once per turn. In that case first attack always hit. Starting with second attack have 40% chance to hit nearest tile. So twice attack is not always twice damage. And twice attack can cause friendly fire.