# Encapsulation, in Theory

<svg viewBox="0 0 1000 390" role="img" aria-label="Encapsulation in theory. Outside code calls an Account object's methods: ada.deposit(100), ada.withdraw(30), ada.balance(). The methods sit on the object's wall and are the only way in. Inside, only the methods touch the internal state, _balance, which is 70. Outside code reaching straight in with ada._balance = 1000000 is stopped at the wall: not allowed." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:18px">
<text x="20" y="22" font-size="15" fill="#2dd4bf">OUTSIDE CODE</text>
<text x="430" y="22" font-size="15" fill="#2dd4bf">ada: AN ACCOUNT OBJECT</text>
<rect x="430" y="34" width="550" height="336" rx="12" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="20" y="114" style="fill:var(--md-accent)">ada.deposit(100)</text>
<text x="20" y="182" style="fill:var(--md-accent)">ada.withdraw(30)</text>
<text x="20" y="250" style="fill:var(--md-accent)">ada.balance()</text>
<g stroke-width="2" stroke="currentColor"><line x1="222" y1="108" x2="326" y2="108"/><line x1="222" y1="176" x2="326" y2="176"/><line x1="192" y1="244" x2="326" y2="244"/></g>
<g fill="currentColor"><polygon points="338,108 326,102 326,114"/><polygon points="338,176 326,170 326,182"/><polygon points="338,244 326,238 326,250"/></g>
<g stroke="currentColor" stroke-width="2" style="fill:var(--md-bg)"><rect x="340" y="84" width="220" height="48" rx="8"/><rect x="340" y="152" width="220" height="48" rx="8"/><rect x="340" y="220" width="220" height="48" rx="8"/></g>
<g text-anchor="middle" fill="currentColor"><text x="450" y="114">deposit()</text><text x="450" y="182">withdraw()</text><text x="450" y="250">balance()</text></g>
<g stroke-width="2" style="stroke:var(--md-muted)"><line x1="562" y1="108" x2="678" y2="108"/><line x1="562" y1="176" x2="678" y2="176"/><line x1="562" y1="244" x2="678" y2="244"/></g>
<g style="fill:var(--md-muted)"><polygon points="690,108 678,102 678,114"/><polygon points="690,176 678,170 678,182"/><polygon points="690,244 678,238 678,250"/></g>
<text x="710" y="70" font-size="15" fill="#2dd4bf">INTERNAL STATE</text>
<rect x="692" y="84" width="260" height="184" rx="10" fill="none" stroke-width="2" stroke-dasharray="6 5" style="stroke:var(--md-highlight)"/>
<text x="822" y="184" text-anchor="middle" fill="currentColor">_balance  <tspan style="fill:var(--md-highlight)">70</tspan></text>
<text x="600" y="316" font-size="15" style="fill:var(--md-muted)">the methods hold the rules,</text>
<text x="600" y="340" font-size="15" style="fill:var(--md-muted)">and only they touch the state</text>
<text x="20" y="334" style="fill:var(--md-highlight)">ada._balance = 1000000</text>
<line x1="272" y1="328" x2="396" y2="328" stroke-width="2" stroke-dasharray="6 5" style="stroke:var(--md-highlight)"/>
<g stroke-width="3.5" style="stroke:var(--md-highlight)"><line x1="402" y1="316" x2="424" y2="340"/><line x1="424" y1="316" x2="402" y2="340"/></g>
<text x="20" y="362" font-size="15" style="fill:var(--md-muted)">reaching in: not allowed</text>
</svg>

<!-- notes -->
This is encapsulation as OO textbooks describe it. Outside code only calls methods. The methods are the object's public face, and they rely on internal state that no one else can see or touch.
Why it's worth having: the rules live in one place. deposit() refuses a negative amount and withdraw() refuses to overdraw, so a balance can never go wrong, because nothing else can change it. And you could change how the balance is stored without breaking any outside code.
Languages like Java and C++ enforce this: mark a field private and reaching in from outside is an error.
Ask: so what happens if we try that in Python?
LIVE, in a Python session:
class Account: __init__ sets self._balance = 0; deposit(amount) and balance() as usual (it's in week 5's 05_classes.ipynb, section 3).
ada = Account("Ada"); ada.deposit(100)
ada._balance = -1_000_000
ada.balance() gives -1000000. No error, and deposit's rule never ran. ada.__dict__ shows {'owner': 'Ada', '_balance': -1000000}: it's an ordinary attribute.
The leading underscore is only a convention: "internal, please don't touch." Python enforces nothing.
If someone asks about two underscores: self.__balance is renamed to _Account__balance. ada.__balance raises AttributeError, but ada._Account__balance works fine, so it isn't private either. It exists to avoid name clashes in subclasses.
The takeaway: in Python, encapsulation is a design choice, not a lock. It's a good idea if you want to program in an OO style: keep the rules in the methods, and don't reach into another object's underscore attributes. That's the discipline for tonight's Breakout classes.
