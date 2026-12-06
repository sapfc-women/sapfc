# SAPFC Women short links

Forwarding pages for the SAPFC Women away link.

- `/sapfc/away` opens the away page (players say when they cannot make training or a game).
- `/sapfc/away?d=yyyy-mm-dd` opens it straight to one session.
- `card-text.png` is the WhatsApp preview image (square, "Can't make training?"). `card-sq.png` and `card.png` are older versions.

## Sharing

Share `https://sapfc-women.github.io/sapfc/away?v=2`. The `v` value does nothing on the page; it only makes WhatsApp and Facebook fetch a fresh preview instead of a cached one. Bump it (`v=3`, ...) whenever the preview card or title changes. With a date, use `&`: `/sapfc/away?d=yyyy-mm-dd&v=2`.

The real page is the Apps Script web app; these files only forward to it.
