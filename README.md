# Pong

The classic two-player Pong game, written in Python with the built-in `turtle` module.

## Play

You need Python 3 with Tkinter. The Python installer for Windows includes it. On Ubuntu or Debian, run
`sudo apt install python3-tk`. There is nothing else to install.

```bash
git clone https://github.com/ParthGawli37/Pong-game.git
cd "Pong-game/Pong game"
python main.py
```

| Player | Up | Down |
|---|---|---|
| Left paddle | `w` | `s` |
| Right paddle | Up arrow | Down arrow |

You score when the other player misses the ball. Each hit makes the ball about 10% faster, and it goes back to
its starting speed after a point. There is no winning score: play until you close the window.

## Files

| File in `Pong game/` | What it does |
|---|---|
| `main.py` | The window, the keys and the game loop |
| `paddle.py` | A paddle and its movement |
| `ball.py` | The ball, its bounces and its speed |
| `score_board.py` | The two scores |
