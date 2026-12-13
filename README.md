# SkyVerse Wiki

The item wiki for the Roblox game SkyVerse: every obtainable item, how to get it, shops, mob drops and the player market.

- `index.html`: the whole site (one page, hash routes like `#diamond`, `#market`)
- `data.json`: every item, built from the game's own files
- `market.json`: player market values, updated every day from vending machine trades
- `icons.webp`, `pics/`, `banner_*.jpg`, `wood.jpg`: pictures

Hosted on Netlify from this repo. Every push goes live in about a minute.

## Security
`_headers` sets strict browser security rules (Content-Security-Policy, HSTS, no framing, no sniffing).
The CSP allows the page's one inline script by its sha256 hash: **if you edit the `<script>` in index.html,
recompute the hash** (`python3 -c "import re,hashlib,base64;s=open('index.html').read();x=re.findall(r'<script>(.*?)</script>',s,re.S)[0];print(base64.b64encode(hashlib.sha256(x.encode()).digest()).decode())"`)
and put it in `_headers`, or the site will go blank.
