# One Refactoring

<svg viewBox="0 0 940 400" role="img" aria-label="One refactored design. Media, with from_json, detail_lines, and facts, is the parent of Movie and Show, which each override facts. ListPane, with show and row, has any number of Media objects. SearchPane is a ListPane that overrides compose and row and adds on_input_submitted." style="width:100%;height:auto;max-height:60vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="40" y="20" width="280" height="134" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="180" y="48" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">Media</text>
<line x1="40" y1="62" x2="320" y2="62" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="56" y="88" font-size="17" fill="currentColor">from_json()  @classmethod</text>
<text x="56" y="114" font-size="17" fill="currentColor">detail_lines(data)</text>
<text x="56" y="140" font-size="17" fill="currentColor">facts(data)</text>
<rect x="20" y="250" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="95" y="278" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Movie</text>
<line x1="20" y1="292" x2="170" y2="292" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="36" y="318" font-size="17" fill="currentColor">facts(data)</text>
<rect x="190" y="250" width="150" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="265" y="278" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Show</text>
<line x1="190" y1="292" x2="340" y2="292" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="206" y="318" font-size="17" fill="currentColor">facts(data)</text>
<polygon points="180,154 190,172 170,172" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M180 172 V210 H95 V250" fill="none" stroke-width="2" stroke="currentColor"/>
<path d="M180 210 H265 V250" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="620" y="20" width="300" height="108" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="770" y="48" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">ListPane</text>
<line x1="620" y1="62" x2="920" y2="62" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="636" y="88" font-size="17" fill="currentColor">show(items)</text>
<text x="636" y="114" font-size="17" fill="currentColor">row(item)</text>
<rect x="645" y="250" width="250" height="134" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="770" y="278" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">SearchPane</text>
<line x1="645" y1="292" x2="895" y2="292" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="661" y="318" font-size="17" fill="currentColor">compose()</text>
<text x="661" y="344" font-size="17" fill="currentColor">row(item)</text>
<text x="661" y="370" font-size="17" fill="currentColor">on_input_submitted()</text>
<polygon points="770,128 780,146 760,146" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M770 146 V250" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="620,74 608,66 596,74 608,82" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M596 74 H320" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="332" y="66" font-size="16" style="fill:var(--md-highlight)">*</text>
<text x="458" y="98" text-anchor="middle" font-size="14" style="fill:var(--md-muted)">a pane has * Media items</text>
</svg>

<span class="accent">Who wrote a test first?</span>

<!-- notes -->
The debrief, after the lab. Ask first: who wrote a test before changing anything? Then: what did it test? A test of models.py (movie_from_json returns the right title) is natural, but it breaks the moment the refactor renames movie_from_json to Movie.from_json: it was pinned to the old design. A test of what the app DOES survives any refactoring. The instructor folder's test_explorer.py drives the app headless (Textual's app.run_test()): the first row of each list, a search, the popup text. It passes on the given app AND on the refactored one: that's the proof.
Then have two or three pairs show one fix each. Then this slide: one possible design (explorer_refactored/ in the instructor folder).
Left: Media is the base class. from_json is a class method steered by class attributes (NAME_FIELD, DATE_FIELD: "title" vs "name", "release_date" vs "first_air_date"). detail_lines builds the popup and calls self.facts(data), which Movie and Show each override: director and runtime, or creator and seasons. Polymorphism replaces the if kind == "movie" chain.
Right: one ListPane class replaces four copies. Each list is a ListPane that HAS a loader (a lambda) and a sort key: a new list is one line in compose(). SearchPane IS A ListPane, plus a search box and a Type column (super().compose(), super().row()).
Both arrows from week 6: the triangle (is a) and the diamond (has a), with week 7's cardinality.
Two inheritance gotchas from building this app: a Screen subclass can't use self.id or self.title (Screen already has them), and the app's CSS rule for Screen also matched the popup screen (a DetailScreen is a Screen). Inheriting means inheriting the parent's names, too.
Answer key with all nine warning signs: WARNING_SIGNS.md.
