# Riccardo Lazzari — sito personale

Sito statico in due lingue, senza build.

- `index.html` — italiano
- `en.html` — inglese
- `styles.css` — stili condivisi (tema chiaro/scuro automatico)
- `.nojekyll` — dice a GitHub Pages di servire i file così come sono

Per vederlo in locale basta aprire `index.html` nel browser.

## Pubblicazione su GitHub Pages

Il repository si chiama `riclazza.github.io`, quindi il sito risponde a
https://riclazza.github.io

1. Crea il repository pubblico e fai il push:

   ```bash
   gh repo create riclazza.github.io --public --source . --remote origin --push
   ```

2. Attiva Pages dal branch `main`, cartella principale:

   ```bash
   gh api -X POST repos/riclazza/riclazza.github.io/pages -f "source[branch]=main" -f "source[path]=/"
   ```

   Oppure da GitHub: Settings → Pages → Deploy from a branch → `main` / `(root)`.

Dopo un paio di minuti il sito è online. Ogni push su `main` lo aggiorna.

## Email nei commit

I commit usano l'indirizzo noreply di GitHub, impostato solo per questo
repository (`git config user.email`). L'indirizzo personale non compare né nei
file né nella cronologia.
