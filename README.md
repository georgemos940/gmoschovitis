# gmoschovitis

Personal homepage, 1995 edition.

**Live:** https://georgemos940.github.io/gmoschovitis/

A one-page site that behaves like an old desktop: boot screen, draggable windows, Start menu, MS-DOS prompt, Minesweeper, a screensaver, and a cat that lives on the desktop.

## Files

- `index.html` – the whole site, one file, no build step, no framework
- `sites.txt` – the list shown in **My Websites**. Add one domain per line and commit; the page picks it up on next load
- `wall-athens.jpg`, `wall-clouds.jpg` – wallpapers, switchable from Display Properties
- `.github/workflows/pages.yml` – deploys to GitHub Pages on every push to `main`

## Adding a website

Edit `sites.txt`:

```
domain.gr
domain.gr | Display name | icon
```

Icons: `web`, `pap`, `bug`, `fire`, `quake`, `pegasus`, `agro`, `folder`, `doc`, `mail`. Leave it out and one is picked from the domain name.
