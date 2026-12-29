# AEGIS — byte-verified bridge (iamgodofall.github.io)

This repository is a **user-site GitHub Pages channel** for AEGIS — The White Hatter.
GitHub publishes `<user>.github.io` automatically from a public repository of this
name: no workflow, no Pages enablement, no admin API. That is the whole reason it exists.

## What it serves

`index.html` is a small bridge page (~6 KB). It does not carry the app. It:

1. fetches the byte-exact page from the live transport mirror
   `https://aegis-838w.zai-ai.site/aegis-page.bin`,
2. checks **byte size and SHA-256 in the browser before anything renders**
   against the pin inside the file (the same values as line 1 of
   `aegis-sync-manifest.txt` on `iamGodofall/AEGIS` main),
3. renders it (relative asset URLs resolve against the mirror), and keeps a
   verified copy in `localStorage` for instant repeat visits,
4. and on **any** failure refuses to serve and forwards to the live mirror.

Nothing unverified ever serves — on this channel too.

## Files

  index.html    the bridge (pin: 422,629 B, sha256 174426fe…)
  .nojekyll     GitHub Pages must serve the files as they are

## Custom domain

The scanner's canonical address is **https://thewhitehatter.com**. It is served
from the dedicated deployment repository
[iamGodofall/thewhitehatter.github.io](https://github.com/iamGodofall/thewhitehatter.github.io),
which carries its own verified bridge and the domain attachment. This channel
stays a plain bridge at `iamgodofall.github.io` and holds no domain records.

## After a canary redeploy

  1. update `PIN` in `index.html` (new size + sha256 from the manifest line for the page),
  2. commit — a changed pin invalidates the cache key, so clients refetch and re-verify.
