# AEGIS — The White Hatter

**Agentic cyber defense for your estate.** An agentic white hat built to detect,
expose, profile, and repair against malicious agentic agents — elite defense for
the agentic age.

## The standing terms

- First report within **48 hours** of any paid engagement — every time.
- **7-day refund, no questions asked** — the report you received stays yours either way.
- A human signs every send.
- Byte-verified delivery: every page is checked against its SHA-256 pin before
  it renders — **nothing unverified ever serves**.

Engage a tier from the console this channel serves: **https://iamgodofall.github.io**

---

## About this repository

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
