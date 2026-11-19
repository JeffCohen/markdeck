---
label: uv add, sync, run (1 of 3)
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

&nbsp;

<!-- col -->

&nbsp;

</div>

<!-- notes -->
The three commands they'll use every week from here on. Output trimmed from a real run in 04_web/.
uv add requests: downloads requests and everything it depends on (5 packages: requests needs certifi, charset-normalizer, idna, urllib3), installs them into .venv/, adds "requests>=2.34" to pyproject.toml, and writes the exact versions to uv.lock. Run it once per package. uv remove undoes it.
