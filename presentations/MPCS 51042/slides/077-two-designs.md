# Two Designs, One Game

<span class="accent">Functions</span>

<div class="code-sm">

```python
while running:
    running, restart = handle_events(lives, bricks)
    if restart:
        paddle, ball, speed, bricks, lives, score = new_game()
    move_paddle(paddle, keys, bounds)
    if not game_over(lives, bricks):
        speed, lives, score = move_ball(ball, speed, paddle, bricks, lives, score)
    draw(screen, font, paddle, ball, bricks, lives, score)
```

</div>

<span class="accent">Objects</span>

<div class="code-sm">

```python
while running:
    for event in pygame.event.get():
        ...                                   # quit, or Space to play again
    game.update(keys, bounds)
    game.draw(screen, font)
```

</div>

<!-- notes -->
The two main() loops side by side. Same game, same tests passing. (Trimmed to fit: keys and bounds stand in for the full expressions, and the objects version's event loop is elided: it's the same quit/Space check, with game.over() and game = Game().)
Ask the class, then let them argue:
Where does the state live? Functions: six loose variables in main(), passed around. Objects: inside the objects; main() holds one name, game.
Which is easier to change? Add a second ball: functions version touches nearly every signature. Objects version: Game gets a list of balls.
Which is easier to read? The functions version shows every value flowing in and out; some people find that clearer, because nothing is hidden. The objects version hides the details behind names.
Which is easier to test? Both: the functions version tests pure functions with plain values; the objects version builds an object and checks its attributes.
Neither design is "right." Small programs often don't need objects. The question is always: what will be easy to change? That's the lab.
