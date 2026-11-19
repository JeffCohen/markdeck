# How Many? Cardinality

<svg viewBox="0 0 1000 340" role="img" aria-label="Cardinality: how many of the part the whole has, written at the part's end of the line. 1 means exactly one, an attribute like self.board. 0..1 means zero or one, an attribute that may be None like self.winner. A star means any number, a list like self.bookings. 1..star means at least one, a list that is never empty like self.crew. Examples: a Game has 2 Players; a Board has 0 to 32 Pieces." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:20px">
<g font-size="15" fill="#2dd4bf"><text x="40" y="24">WRITE</text><text x="180" y="24">MEANS</text><text x="560" y="24">IN PYTHON</text></g>
<line x1="40" y1="40" x2="960" y2="40" stroke-width="1" style="stroke:var(--md-muted)"/>
<g style="fill:var(--md-highlight)"><text x="40" y="80">1</text><text x="40" y="124">0..1</text><text x="40" y="168">*</text><text x="40" y="212">1..*</text></g>
<g fill="currentColor"><text x="180" y="80">exactly one</text><text x="180" y="124">zero or one</text><text x="180" y="168">any number</text><text x="180" y="212">at least one</text></g>
<g style="fill:var(--md-accent)"><text x="560" y="80">self.board = Board()</text><text x="560" y="124">self.winner = None</text><text x="560" y="168">self.bookings = []</text><text x="560" y="212">self.crew = [pilot]</text></g>
<line x1="40" y1="240" x2="960" y2="240" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="40" y="298" fill="currentColor">Game</text>
<polygon points="104,292 116,284 128,292 116,300" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<line x1="128" y1="292" x2="268" y2="292" stroke-width="2" stroke="currentColor"/>
<text x="258" y="280" font-size="17" text-anchor="end" style="fill:var(--md-highlight)">2</text>
<text x="280" y="298" fill="currentColor">Player</text>
<text x="540" y="298" fill="currentColor">Board</text>
<polygon points="616,292 628,284 640,292 628,300" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<line x1="640" y1="292" x2="790" y2="292" stroke-width="2" stroke="currentColor"/>
<text x="780" y="280" font-size="17" text-anchor="end" style="fill:var(--md-highlight)">0..32</text>
<text x="802" y="298" fill="currentColor">Piece</text>
</svg>

<!-- notes -->
One more piece of UML, and the last we'll need: how many. UML's official word is multiplicity; you'll hear cardinality more often. Same idea.
Write it at the PART's end of the line, and read it into the sentence: "a Game has 2 Players", "a Board has 0 to 32 Pieces". Full UML puts a number at both ends; we'll only write the part's end.
The reason it matters for code: the number tells you the attribute's shape. 1 is a plain attribute (self.board). 0..1 is an attribute that might be None (self.winner, until someone wins), so the code has to check. * is a list that can be empty (self.bookings). 1..* is a list that must never be empty: something has to enforce that, usually __init__ or a ValueError.
Ask: in Breakout, how many Balls does a Game have? (1.) What changes in the code if it's * instead, the "second ball" lab idea? (self.ball becomes self.balls, a list, and every method that touched the ball loops.)
Tonight's diagrams, the three domains and your Search pane, should all have numbers on their lines.
