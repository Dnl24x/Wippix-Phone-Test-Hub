# Wippix Phone Test Hub

A mobile-first preview hub for testing pages from any branch of [Dnl24x/Desktop](https://github.com/Dnl24x/Desktop).

## GitHub Pages setup

In this repository, open **Settings → Pages** and set **Deploy from a branch**, branch **main**, folder **/ (root)**. Save and wait for the Pages deployment workflow to finish.

The hub fetches the repository's branch list from the GitHub API and previews the selected branch/page using raw.githack. It does not modify, merge, or push to the source repository.

## Preview support

- `index.html` — Wippix website landing page
- `desktop.html` — interactive desktop demo

If a branch does not contain the selected file, its preview will not load.
