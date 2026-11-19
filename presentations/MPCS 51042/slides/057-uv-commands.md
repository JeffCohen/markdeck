---
label: uv add, sync, run (3 of 3)
---
# uv add, sync, run

<div class="cols-3">

### Add a package

<div class="code-sm">

<pre class="highlight language-console"><code><span class="gp">$</span> uv <span class="nb">add</span> requests
Resolved 6 packages
Installed 5 packages
 + certifi
 + charset-normalizer
 + idna
 + requests
 + urllib3
</code></pre>

</div>

<span class="muted">Download it into `.venv/`, record it in `pyproject.toml` and `uv.lock`</span>

<!-- col -->

### Get set up

<div class="code-sm">

<pre class="highlight language-console"><code><span class="gp">$</span> uv <span class="nb">sync</span>
Resolved 6 packages
Installed 5 packages
</code></pre>

</div>

<span class="muted">Rebuild `.venv/` from `uv.lock`, exactly as it was</span>

<!-- col -->

### Run with them

<div class="code-sm">

<pre class="highlight language-console"><code><span class="gp">$</span> uv <span class="nb">run</span> weather.py
Chicago  8.9 to 19.7 °C
London  12.3 to 16.0 °C
...

<span class="gp">$</span> uv <span class="nb">run</span> python
&gt;&gt;&gt; import requests
</code></pre>

</div>

<span class="muted">Run with the project's packages</span>

</div>

<!-- notes -->
uv run weather.py: runs the file with the project's packages. It syncs first if anything is missing or out of date, so a teammate can skip straight to uv run. uv run python starts a REPL that can import the project's packages; plain python3 can't.
Plain python3 weather.py fails with ModuleNotFoundError: requests lives in .venv/, which only uv run (or an activated venv) puts on the path.
Ruby analogy, for me: uv add = bundle add, uv sync = bundle install, uv run = bundle exec.
