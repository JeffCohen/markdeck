# Step 2: Plan the Search Pane

Before any code: a class diagram for the Search pane.

* Type a title, see a table of movies
* The classes, a few methods each
* Has a / is a, and how many on every line

<span class="muted">On paper. Keep it: you'll hand in a photo of it with your code.</span>

<!-- notes -->
About 10 minutes, pairs, on paper. Students have seen TMDB's JSON and the finished app's screenshot, but NOT the code: movie.py and the tests come in week7_part2.zip, after this. Don't show the next two slides (Test Fixtures, the lab) until the diagrams are done: both show the given design.
The prompt: what objects does it take to type "Arrival" and see a table of movies? Draw the whole pane, not just what we'll build tonight.
What to expect: a Movie (title, year, rating); the search results (a list of Movies, or a class of their own?); something that talks to TMDB (a function, or a client object that holds the key?); and the pane itself. Every line gets has a / is a and a number: a search has * Movies; a Movie has 0..1 year.
Walk around and ask: whose data does this method change? Read that arrow out loud. Which nouns from the JSON did you leave out, and why?
Don't judge the designs tonight. Students keep their diagram, and week 8's Bowling Kata comes back to how much design the tests actually needed.
Then: hand out week7_part2.zip (unzip into the week7 folder: it adds movie.py, test_movie.py, and save_responses.py to 02_movie_client/).
