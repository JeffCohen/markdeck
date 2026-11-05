# Six Values, Passed Everywhere

<div class="code-sm">

```python
paddle, ball, speed, bricks, lives, score = new_game()
running = True

while running:
    running, restart = handle_events(lives, bricks)

    if restart:
        paddle, ball, speed, bricks, lives, score = new_game()

    move_paddle(paddle, pygame.key.get_pressed(), screen.get_rect())

    if not game_over(lives, bricks):
        speed, lives, score = move_ball(ball, speed, paddle, bricks, lives, score)
    draw(screen, font, paddle, ball, bricks, lives, score)

```

</div>

<div class="muted mt-4">Better: <code>main()</code> reads like a summary. But every function needs the same values in and out.</div>

<!-- notes -->
This is main() after Refactor 1. Read it top to bottom: it says what a frame does. That's a real improvement.
Now look at the arguments. The same six values (paddle, ball, speed, bricks, lives, score) travel into almost every call, and move_ball has to hand three of them back because ints can't be changed in place.
Ask the class: what if we add a seventh thing, say a second ball, or a speed-up counter? Every signature, every return, and every call changes.
That's a design smell: values that always travel together want to live together. Some belong to the ball (rect, speed), some to the game (lives, score). Grouping data with the code that changes it is exactly what objects are for. Next: the break, then objects, then Refactor 2.
Tests: uv run pytest 02_functions. The first five tests are the 01_one_loop safety net, unchanged: the behavior didn't change.
