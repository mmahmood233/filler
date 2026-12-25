# filler

A Rust bot that plays Filler, a two-player game where each side places random pieces on a grid and tries to take more territory than the other. Every new piece must overlap the bot's own territory by exactly one cell and must not touch the opponent's.

## How the bot chooses a move

1. It reads the board and the next piece from standard input.
2. It measures how far each cell is from the opponent.
3. It scores every legal position on closeness to the opponent, room to expand, how much it blocks and how compact its territory stays.
4. It prints the coordinates of the best one.

The weights change between the early, middle and late game. The bot uses no external crates.

## Run it

Build the bot:

```bash
git clone https://github.com/mmahmood233/filler.git
cd filler/solution
make
```

On an Apple Silicon Mac, play a match against one of the supplied robots:

```bash
make test-walle
make test-bender
```

On other systems, use Docker. Run these from `filler/docker_image`:

```bash
docker build -t filler .
docker run -v "$(pwd)/solution":/filler/solution -it filler
# then, inside the container
./linux_game_engine -f maps/map01 -p1 linux_robots/bender -p2 linux_robots/terminator
```

The game engine, maps and robots in `docker_image/` were supplied with the exercise. My code is in `solution/`.

## How it is organised

```
solution/src/
├── main.rs                  reads the game protocol
├── types.rs                 cells, pieces and players
└── game/
    ├── game_state.rs        board and piece parsing
    ├── move_validation.rs   which placements are legal
    ├── scoring.rs           how a placement is scored
    ├── strategy.rs          weights for each phase of the game
    └── move_execution.rs    picks and prints the move
```
