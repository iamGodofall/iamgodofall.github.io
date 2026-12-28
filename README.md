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
  CNAME         thewhitehatter.com — attaches the apex domain to this site
  .nojekyll     GitHub Pages must serve the files as they are

## After a canary redeploy

  1. update `PIN` in `index.html` (new size + sha256 from the manifest line for index.html),
  2. commit — a changed pin invalidates the cache key, so clients refetch and re-verify.

## Hand-over to the permanent static deploy

`iamGodofall/AEGIS` carries a workflow (see `aegis-workflow-source.txt` there) that
deploys the real 12-file delivery set to GitHub Pages as static bytes. Once that
site is live, **delete `CNAME` from this repository** so the custom domain moves
to the static deploy, and keep this bridge as the plain `iamgodofall.github.io` address.

## DNS

  thewhitehatter.com        A      185.199.108.153 · .109.153 · .110.153 · .111.153
  www.thewhitehatter.com    CNAME  iamgodofall.github.io
