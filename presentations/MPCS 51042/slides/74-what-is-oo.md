# Object-Oriented Programming

<svg viewBox="0 0 1000 428" role="img" aria-label="Object-oriented programming organizes a program around objects. Each object keeps its own data and the methods that use and change it. Here a Ball object has a rect and a speed, and methods move and bounce_off; a Paddle has a rect and methods move and draw. Objects work together by calling each other's methods, like ball.bounce_off(paddle)." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:19px">
<text x="500" y="30" text-anchor="middle" font-size="21" fill="currentColor">Organize a program around <tspan style="fill:var(--md-accent)">objects</tspan>: each keeps its own data,</text>
<text x="500" y="60" text-anchor="middle" font-size="21" fill="currentColor">plus the methods that use and change it.</text>
<rect x="80" y="100" width="300" height="230" rx="12" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="100" y="136" font-size="21" font-weight="600" style="fill:var(--md-accent)">ball</text>
<line x1="98" y1="150" x2="362" y2="150" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="100" y="178" font-size="14" fill="#2dd4bf">DATA</text>
<text x="110" y="204" fill="currentColor">rect   speed</text>
<line x1="98" y1="222" x2="362" y2="222" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="100" y="248" font-size="14" fill="#2dd4bf">METHODS</text>
<text x="110" y="276" fill="currentColor">move()</text>
<text x="110" y="306" fill="currentColor">bounce_off()</text>
<rect x="620" y="100" width="300" height="230" rx="12" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="640" y="136" font-size="21" font-weight="600" style="fill:var(--md-accent)">paddle</text>
<line x1="638" y1="150" x2="902" y2="150" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="640" y="178" font-size="14" fill="#2dd4bf">DATA</text>
<text x="650" y="204" fill="currentColor">rect</text>
<line x1="638" y1="222" x2="902" y2="222" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="640" y="248" font-size="14" fill="#2dd4bf">METHODS</text>
<text x="650" y="276" fill="currentColor">move()</text>
<text x="650" y="306" fill="currentColor">draw()</text>
<line x1="384" y1="200" x2="602" y2="200" stroke-width="2.5" style="stroke:var(--md-highlight)"/>
<polygon points="616,200 602,207 602,193" style="fill:var(--md-highlight)"/>
<text x="500" y="186" text-anchor="middle" font-size="17" style="fill:var(--md-highlight)">ball.bounce_off(paddle)</text>
<g font-size="17">
<text x="80" y="386" fill="currentColor"><tspan style="fill:var(--md-accent)">encapsulation</tspan>  each object guards its own data</text>
<text x="80" y="416" style="fill:var(--md-muted)">inheritance, polymorphism: week 8</text>
</g>
</svg>

<!-- notes -->
A working definition: object-oriented programming organizes a program around objects. Each object bundles its own data (attributes) with the methods that use and change that data.
Objects work together by calling each other's methods: ball.bounce_off(paddle) asks the ball to bounce off that paddle. The ball looks at the paddle's rect; it doesn't need to know anything else about it.
They've been doing this since week 3 (Movie, MyList) and week 5 (Counter, Account, Duration, the tournament bots). Tonight we use it as a DESIGN tool: deciding which data belongs together, and which object should own which job.
Encapsulation is the idea for tonight: each object is responsible for its own data. The rest of the program asks it to do things instead of reaching in and changing its data.
The other two big OO ideas, inheritance (a class built on another class) and polymorphism (different objects answering the same method call; in Python, duck typing), come in week 8.
Contrast with what they know: imperative code is steps that change shared variables; functional code is expressions with no changes. OO code is objects that each manage their own changes.
