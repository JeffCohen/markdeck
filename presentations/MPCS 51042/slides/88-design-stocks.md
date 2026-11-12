# Stock Ticker: One Design

<svg viewBox="0 0 1000 345" role="img" aria-label="One possible class diagram for a stock ticker. The Exchange, with list(stock) and update(symbol, price), has Stocks. A Watchlist has Alerts, each with triggered(price). A Portfolio has Holdings, and each Holding has a Stock." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="20" y="10" width="250" height="108" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="145" y="38" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">Exchange</text>
<line x1="20" y1="52" x2="270" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="36" y="78" font-size="17" fill="currentColor">list(stock)</text>
<text x="36" y="104" font-size="17" fill="currentColor">update(symbol, price)</text>
<rect x="375" y="10" width="250" height="108" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="500" y="38" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Watchlist</text>
<line x1="375" y1="52" x2="625" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="391" y="78" font-size="17" fill="currentColor">add(alert)</text>
<text x="391" y="104" font-size="17" fill="currentColor">check(exchange)</text>
<rect x="730" y="10" width="250" height="108" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="855" y="38" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Portfolio</text>
<line x1="730" y1="52" x2="980" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="746" y="78" font-size="17" fill="currentColor">buy(stock, shares)</text>
<text x="746" y="104" font-size="17" fill="currentColor">value()</text>
<polygon points="145,118 153,130 145,142 137,130" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M145 142 V190" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="500,118 508,130 500,142 492,130" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M500 142 V190" fill="none" stroke-width="2" stroke="currentColor"/>
<polygon points="855,118 863,130 855,142 847,130" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M855 142 V190" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="20" y="190" width="250" height="108" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="145" y="218" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Stock</text>
<line x1="20" y1="232" x2="270" y2="232" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="36" y="258" font-size="17" fill="currentColor">price()</text>
<text x="36" y="284" font-size="17" fill="currentColor">update(price)</text>
<rect x="390" y="190" width="220" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="500" y="218" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Alert</text>
<line x1="390" y1="232" x2="610" y2="232" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="406" y="258" font-size="17" fill="currentColor">triggered(price)</text>
<rect x="730" y="190" width="250" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="855" y="218" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Holding</text>
<line x1="730" y1="232" x2="980" y2="232" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="746" y="258" font-size="17" fill="currentColor">value()</text>
<polygon points="855,272 863,284 855,296 847,284" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M855 296 V330 H145 V298" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="153" y="184" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">*</text>
<text x="508" y="184" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">*</text>
<text x="863" y="184" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">*</text>
<text x="153" y="318" font-size="16" text-anchor="start" style="fill:var(--md-highlight)">1</text>
</svg>

<!-- notes -->
One possible design. Compare with the groups'.
The Exchange has the Stocks and is the one place prices change: update(symbol, price). Everything else reads prices; nothing else writes them (encapsulation).
A Portfolio has Holdings, and a Holding has a Stock plus a number of shares. Holding is the noun people miss: "a portfolio holds shares of stocks" hides it. Portfolio.value() asks each holding for its value(), which asks its stock for price(): each object answers for its own data.
Watchlist.check(exchange) asks each Alert whether it's triggered(price). Discussion: who should notice a price change? Here the watchlist asks (polling). The other way is for the Exchange to tell everyone who's interested when a price changes: that's the Observer pattern, and it's how real tickers work.
Money in floats: callback to week 2's 0.1 + 0.2 (and this week's split-the-bill homework). Real systems use whole cents or Decimal.
Where's "ticker"? The scrolling display is just one more reader of Exchange prices.
Cardinality: an Exchange, a Watchlist, and a Portfolio each have any number (*) of their parts; a Holding has exactly 1 Stock. Ask: can a Portfolio have zero Holdings? (Yes: a new account. That's why it's *, not 1..*.)
