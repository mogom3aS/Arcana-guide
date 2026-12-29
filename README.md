# Emperor Arcana Guide

A fork of the layout and widgets from https://github.com/interlockme/deathblade, filled with the Emperor Arcana guide by @heyitssoar and @____lightw.

## Publish on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (including `.github`).
2. Wait for the "Deploy site" action to finish.
3. Settings > Pages > Deploy from a branch > `gh-pages` / root.
4. Change `site_url` in `mkdocs.yml` to your address.

## Edit
Text lives in `docs/*.md`. Skill, build and Ark Passive data live in `docs/javascripts/`.

## Preview locally
    pip install -r requirements.txt
    mkdocs serve

## Still to fill in
- Dark Collection (221) build.
- Names of the Emperor enlightenment nodes at tiers 2-4 (`ap-node-names.js`).
