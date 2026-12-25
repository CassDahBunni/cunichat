# cunichat

PictoChat × mIRC archive of the Globdish bot chat log.

`index.html` is the original self-contained app (do not edit it). `/` serves that file. `public/index.html` is a byte-identical copy for static hosts that read from `public/`.

Requires Node.js 18+ for local preview.

```bash
node server.js
```

Then visit http://127.0.0.1:4173/

Optional environment variables:

- `PORT` — listen port (default `4173`)
- `HOST` — bind address (default `0.0.0.0`)
