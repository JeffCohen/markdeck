# Aviation: One Design

<svg viewBox="0 0 1000 436" role="img" aria-label="One possible class diagram for an airline. Flight, with book(passenger), depart(), and assign(crew), has an Aircraft and has Airports. A Flight has Bookings and CrewMembers. A Booking has a Passenger. Pilot and Attendant are each a CrewMember." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="380" y="10" width="240" height="134" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="500" y="38" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">Flight</text>
<line x1="380" y1="52" x2="620" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="396" y="78" font-size="17" fill="currentColor">book(passenger)</text>
<text x="396" y="104" font-size="17" fill="currentColor">depart()</text>
<text x="396" y="130" font-size="17" fill="currentColor">assign(crew)</text>
<rect x="20" y="36" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="130" y="64" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Aircraft</text>
<line x1="20" y1="78" x2="240" y2="78" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="36" y="104" font-size="17" fill="currentColor">seat_count()</text>
<rect x="760" y="36" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="870" y="64" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Airport</text>
<line x1="760" y1="78" x2="980" y2="78" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="776" y="104" font-size="17" fill="currentColor">departures()</text>
<polygon points="380,77 368,69 356,77 368,85" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M356 77 H240" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="620,77 632,69 644,77 632,85" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M644 77 H760" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="440,144 448,156 440,168 432,156" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M440 168 V190 H260 V214" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="560,144 568,156 560,168 552,156" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M560 168 V190 H740 V214" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="150" y="214" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="260" y="242" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Booking</text>
<line x1="150" y1="256" x2="370" y2="256" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="166" y="282" font-size="17" fill="currentColor">cancel()</text>
<rect x="630" y="214" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="740" y="242" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">CrewMember</text>
<line x1="630" y1="256" x2="850" y2="256" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="646" y="282" font-size="17" fill="currentColor">schedule()</text>
<polygon points="260,296 268,308 260,320 252,308" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M260 320 V344" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="150" y="344" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="260" y="372" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Passenger</text>
<line x1="150" y1="386" x2="370" y2="386" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="166" y="412" font-size="17" fill="currentColor">bookings()</text>
<polygon points="740,296 750,314 730,314" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M740 314 V330 H620 V344" fill="none" stroke-width="2" stroke="currentColor"/>
<path d="M740 330 H860 V344" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="252" y="70" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">1</text>
<text x="752" y="70" font-size="16" text-anchor="end" style="fill:var(--md-highlight)">2</text>
<text x="268" y="208" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">*</text>
<text x="748" y="208" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">1..*</text>
<text x="268" y="338" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">1</text>
<rect x="520" y="344" width="200" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="620" y="372" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Pilot</text>
<line x1="520" y1="386" x2="720" y2="386" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="536" y="412" font-size="17" fill="currentColor">fly()</text>
<rect x="760" y="344" width="200" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="860" y="372" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Attendant</text>
<line x1="760" y1="386" x2="960" y2="386" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="776" y="412" font-size="17" fill="currentColor">serve()</text>
</svg>

<!-- notes -->
One possible design, not THE answer. Compare with what the groups drew.
Flight is the center: almost every sentence in the description mentions it. It has an Aircraft, has Airports (departure and arrival), has Bookings, has a crew.
Booking is the noun people miss. "Passengers book seats on flights": the booking is its own thing, with a seat and a status, so a Passenger can have many and cancel one without touching the others.
Pilot and Attendant are each a CrewMember (is a): they share a schedule but do different jobs. Inheritance details are week 8.
Discussion: is Seat a class, or just a string like "14C"? Is Airport a class, or just a code like "ORD"? Start with the simplest thing; promote it to a class when it needs behavior of its own.
Where did "airline" go? It's in the description, but nothing in the system needs it yet. Not every noun becomes a class.
Cardinality, written at the part's end: a Flight has 1 Aircraft, 2 Airports (departure and arrival), any number (*) of Bookings, and at least one (1..*) CrewMember. A Booking has exactly 1 Passenger. In code: 1 is an attribute, * is a list.
