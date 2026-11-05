---
label: uv add, sync, run (2 of 3)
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

&nbsp;

</div>

<!-- notes -->
uv sync: makes .venv/ match uv.lock exactly. Use it after you clone or unzip someone's project, or after deleting .venv/. It's fast the second time: uv caches downloads.
