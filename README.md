# Space corridor

A small SDL2 game in C: fly a spaceship through walls of meteorites and reach the finish line. First-year lab project at Université de Lorraine, 2023.

## Building and running

Requires SDL2 and SDL2_ttf.

```bash
cd project
make
./spacecorridor
```

## Layout

```
project/
  main.c             game loop
  space_logics.c/.h  game state, collisions
  space_graphics.c/.h rendering
  space_const.h      constants
  ressources/        sprites
```

## Authors

[Denys Shcherba](https://github.com/sstrigidae) and [Ivan Osadtsiv](https://github.com/noyorez).
