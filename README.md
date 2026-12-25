# cunichat

PictoChat × mIRC archive of the Globdish bot chat log.

`index.html` is the original self-contained app (do not edit it). This folder is a zero-dependency Node static server: `/` returns that file.

Requires Node.js 18+.

```bash
npm start
```

Then visit http://127.0.0.1:4173/

Optional environment variables:

- `PORT` — listen port (default `4173`)
- `HOST` — bind address (default `127.0.0.1`)
