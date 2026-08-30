# a11y-demo-fixture

A deliberately inaccessible page, used as the demo target for Curbcut.

The markers in `index.html` seed six defects. axe-core resolves them to
seven node-level violations across five rules, because one marker (a linked
image with no accessible name) trips two rules at once.
