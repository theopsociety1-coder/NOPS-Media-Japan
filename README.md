# NOPS Japan

Japanese edition of the NOPS website (日本語 ⇄ English), in the same bold editorial design as nopsociety.vercel.app.
Static site: one `index.html`, no build step.

| Path | What it is |
|---|---|
| `index.html` | The whole site — opens in Japanese; the English button switches language |
| `reports.json` | Entries for the 最新のレポート / Latest reports archive — see `REPORTS.md` (titles can carry `ja` and `en`) |
| `media/` | Hero video + poster — see `media/README.md` |
| `fonts/` | Self-hosted Archivo, Instrument Serif, JetBrains Mono (SIL OFL); Japanese uses Noto Sans JP / Noto Serif JP from Google Fonts |
| `vendor/` | Motion and anime.js v5, vendored (MIT) |

The 한국어 link goes to the main site, nopsociety.vercel.app.
