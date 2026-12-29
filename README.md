# AEGIS — byte-verified bridge (iamgodofall.github.io)

This repository is a **user-site GitHub Pages channel** for AEGIS — The White Hatter.
GitHub publishes `<user>.github.io` automatically from a public repository of this
name: no workflow, no Pages enablement, no admin API. That is the whole reason it exists.

## What it serves

`index.html` is a small bridge page. It does not carry the app. It:

1. fetches the page from the live transport mirror,
2. checks **byte size and SHA-256 in the browser before anything renders**
   against the pin inside the file,
3. renders it — asset and API URLs are rewritten to the mirror, while every
   link stays on this address — and keeps a verified copy in `localStorage`
   for instant repeat visits,
4. and on **any** failure refuses to serve and asks for a reload.

Nothing unverified ever serves — on this channel too.

## Files

  index.html    the bridge
  .nojekyll     GitHub Pages must serve the files as they are

## After a redeploy

  1. update `PIN` in `index.html` (new size + sha256),
  2. commit — a changed pin invalidates the cache key, so clients refetch and re-verify.
