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
  CNAME         not present yet — two-phase attach, see below

## CNAME / thewhitehatter.ai — two-phase attach

`thewhitehatter.ai` is the canonical domain (thewhitehatter.com is taken — parked
on dead AWS ELB IPs, never ours). A CNAME file *now*, before the domain is
registered and resolving, would turn `iamgodofall.github.io` into a 301 into a
dead end. The domain gets attached in one move, after purchase:

1. register `thewhitehatter.ai`, then point the apex A records at GitHub Pages
   (see DNS below),
2. add `CNAME` containing `thewhitehatter.ai` — from that moment the apex
   serves this site and `iamgodofall.github.io` 301s to it.

Until then this address serves the bridge directly, byte-verified.

## After a canary redeploy

  1. update `PIN` in `index.html` (new size + sha256 from the manifest line for index.html),
  2. commit — a changed pin invalidates the cache key, so clients refetch and re-verify.

## Hand-over to the permanent static deploy

`iamGodofall/AEGIS` carries a workflow (see `aegis-workflow-source.txt` there) that
deploys the real 12-file delivery set to GitHub Pages as static bytes. Once that
site is live, **delete `CNAME` from this repository** so the custom domain moves
to the static deploy, and keep this bridge as the plain `iamgodofall.github.io` address.

## DNS

  thewhitehatter.ai        A      185.199.108.153 · .109.153 · .110.153 · .111.153
  www.thewhitehatter.ai    CNAME  iamgodofall.github.io
