# Modeling a Domain

<svg viewBox="0 0 1000 340" role="img" aria-label="Three steps for modeling a domain, using the sentence: A player moves a piece on the board. Step 1: nouns become candidate classes: Player, Piece, Board. Step 2: verbs become methods, owned by whoever's data they change: moves becomes Player.move(). Step 3: relationships become arrows: Board has a Piece, drawn with a hollow diamond; Knight is a Piece, drawn with a hollow triangle." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:19px">
<text x="500" y="40" text-anchor="middle" font-size="26" fill="currentColor">A <tspan style="fill:var(--md-accent)">player</tspan> <tspan style="fill:var(--md-highlight)">moves</tspan> a <tspan style="fill:var(--md-accent)">piece</tspan> on the <tspan style="fill:var(--md-accent)">board</tspan>.</text>
<g fill="none" stroke-width="2" style="stroke:var(--md-muted)"><rect x="20" y="80" width="300" height="240" rx="12"/><rect x="350" y="80" width="300" height="240" rx="12"/><rect x="680" y="80" width="300" height="240" rx="12"/></g>
<g font-size="15" fill="#2dd4bf"><text x="40" y="112">1. NOUNS → CLASSES</text><text x="370" y="112">2. VERBS → METHODS</text><text x="700" y="112">3. HAS A / IS A</text></g>
<g style="fill:var(--md-accent)"><text x="40" y="160">Player</text><text x="40" y="196">Piece</text><text x="40" y="232">Board</text></g>
<text x="40" y="296" font-size="14" style="fill:var(--md-muted)">candidates: some get cut</text>
<text x="370" y="160" style="fill:var(--md-highlight)">moves</text>
<text x="370" y="196" style="fill:var(--md-muted)">↓</text>
<text x="370" y="232" fill="currentColor">Player.move()</text>
<text x="370" y="276" font-size="14" style="fill:var(--md-muted)">owned by whoever's data</text>
<text x="370" y="296" font-size="14" style="fill:var(--md-muted)">it changes</text>
<text x="700" y="166" fill="currentColor">Board</text>
<polygon points="764,160 776,152 788,160 776,168" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<line x1="788" y1="160" x2="868" y2="160" stroke-width="2" stroke="currentColor"/>
<text x="876" y="166" fill="currentColor">Piece</text>
<text x="700" y="190" font-size="14" style="fill:var(--md-muted)">has a</text>
<text x="700" y="246" fill="currentColor">Knight</text>
<line x1="778" y1="240" x2="852" y2="240" stroke-width="2" stroke="currentColor"/>
<polygon points="852,230 870,240 852,250" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<text x="876" y="246" fill="currentColor">Piece</text>
<text x="700" y="270" font-size="14" style="fill:var(--md-muted)">is a</text>
</svg>

<!-- notes -->
Week 6 ended with a diagram of a design we'd already written (Breakout). Now we go the other way: start from a description and design the classes BEFORE the code. Same UML as last week: a box with the name and methods, a hollow diamond for "has a", a hollow triangle for "is a".
1. Underline the nouns: those are candidate classes. Candidates, because some turn out to be plain values (a seat number, a price) and some aren't needed at all.
2. Circle the verbs: those are candidate methods. The question for each one: whose data does it change? That object owns the method (Breakout: bounce_off_walls went to Ball).
3. Draw the relationships. "Has a" (the board has pieces) and "is a" (a knight is a piece). If saying the sentence out loud sounds wrong, the arrow is wrong.
No right answer here, only designs that are easier or harder to change.
Keep the diagrams: drawing a design before the code is a habit we'll test against in week 8.
