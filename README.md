# The Shake Shed

A website I built for The Shake Shed, a small business selling fresh juices, protein shakes and
protein balls.

**Live:** https://theshakeshed.vercel.app

## The problem and the approach

The menu and photos change, and the owner shouldn't need a developer each time. So the products and
photos live in a content editor (Sanity) instead of the code. The owner edits them in a browser, clicks
Publish, and the site shows the change on the next refresh, with no redeploy.

- **Menu:** products can be added, removed, reordered and placed in different sections.
- **Photos:** the hero images and photo grid are editable too, with alt text for each one.
- **Guide:** there is a [short guide for the owner](docs/EMMA.md), written for someone who doesn't code.

Some text, such as the intro, the stockists and the footer, is still in the code.

## How I built this

The main choices, and why:

- **An editor instead of code changes.** The menu changes, so the owner can update it without me.
- **A guide for the owner.** The handover matters as much as the site, so it has [instructions in plain English](docs/EMMA.md).
- **Not everything is editable.** The intro, stockists and footer are still in the code.

I used Cursor as an AI coding assistant.

## Stack

React · TypeScript · Vite · Sanity · Vercel

| Folder | What it holds |
| --- | --- |
| `src/` | The public website |
| `studio/` | The content editor and its product and photo fields |
| `docs/` | The [owner's guide](docs/EMMA.md) and [setup guide](docs/SETUP.md) |

## Running it

```bash
npm install
npm install --prefix studio
cp .env.example .env   # add your Sanity project ID
npm run dev            # website
npm run studio         # editor
```
