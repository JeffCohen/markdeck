# Chess: One Design

<svg viewBox="0 0 1000 430" role="img" aria-label="One possible class diagram for chess. Game, with play(move) and is_over(), has two Players and a Board. The Board has Pieces. King, Queen, Rook, Bishop, Knight, and Pawn are each a Piece, and each has its own legal_moves()." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="20" y="19" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="130" y="47" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Player</text>
<line x1="20" y1="61" x2="240" y2="61" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="36" y="87" font-size="17" fill="currentColor">choose_move()</text>
<rect x="380" y="6" width="240" height="108" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="500" y="34" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">Game</text>
<line x1="380" y1="48" x2="620" y2="48" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="396" y="74" font-size="17" fill="currentColor">play(move)</text>
<text x="396" y="100" font-size="17" fill="currentColor">is_over()</text>
<rect x="760" y="6" width="220" height="108" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="870" y="34" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Board</text>
<line x1="760" y1="48" x2="980" y2="48" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="776" y="74" font-size="16" fill="currentColor">piece_at(square)</text>
<text x="776" y="100" font-size="16" fill="currentColor">move(piece, square)</text>
<polygon points="380,60 368,52 356,60 368,68" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M356 60 H240" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="620,60 632,52 644,60 632,68" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M644 60 H760" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="870,114 878,126 870,138 862,126" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M870 138 V160 H500 V190" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="250" y="52" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">2</text>
<text x="750" y="52" font-size="16" text-anchor="end" style="fill:var(--md-highlight)">1</text>
<text x="508" y="184" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">0..32</text>
<rect x="390" y="190" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="500" y="218" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Piece</text>
<line x1="390" y1="232" x2="610" y2="232" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="406" y="258" font-size="17" fill="currentColor">legal_moves(board)</text>
<polygon points="500,272 510,290 490,290" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M500 290 V315 H90 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<path d="M500 315 H910 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="15" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="90" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">King</text>
<line x1="15" y1="382" x2="165" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="31" y="408" font-size="15" fill="currentColor">legal_moves()</text>
<path d="M254 315 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="179" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="254" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Queen</text>
<line x1="179" y1="382" x2="329" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="195" y="408" font-size="15" fill="currentColor">legal_moves()</text>
<path d="M418 315 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="343" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="418" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Rook</text>
<line x1="343" y1="382" x2="493" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="359" y="408" font-size="15" fill="currentColor">legal_moves()</text>
<path d="M582 315 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="507" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="582" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Bishop</text>
<line x1="507" y1="382" x2="657" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="523" y="408" font-size="15" fill="currentColor">legal_moves()</text>
<path d="M746 315 V340" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="671" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="746" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Knight</text>
<line x1="671" y1="382" x2="821" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="687" y="408" font-size="15" fill="currentColor">legal_moves()</text>
<rect x="835" y="340" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="910" y="368" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Pawn</text>
<line x1="835" y1="382" x2="985" y2="382" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="851" y="408" font-size="15" fill="currentColor">legal_moves()</text>
</svg>

<!-- notes -->
One possible design. Compare with the groups'.
Game has two Players and a Board; the Board has the Pieces. Game.play(move) asks the board to make the move, then checks is_over().
The six kinds of pieces are each a Piece (is a). Each one answers legal_moves() its own way: the board can ask ANY piece for its moves without knowing what kind it is. That's polymorphism, week 8.
Discussion: should a Piece know where it is, or only the Board? (If both store it, they can disagree.) Is Square a class, or just a (row, col) tuple? Is Move a class? It's a good one: from, to, what it captured, which is exactly what undo or a game record needs.
Pawn is the troublemaker: first move, en passant, promotion. Real designs get messy in the details; the diagram is where you start, not where you stop.
Cardinality: a Game has exactly 2 Players and 1 Board; a Board has 0..32 Pieces (captures take them away). Ask: why not exactly 32?
