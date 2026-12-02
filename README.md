# Tesi con Andrea Lanzi

Sito statico (GitHub Pages) con le proposte di tesi disponibili e le tesi completate.

- `index.html` – la pagina; non serve modificarla per aggiornare i contenuti.
- `tesi.json` – i dati: `proposte` (da assegnare) e `completate`.
  - `email`: indirizzo per il pulsante «Mi interessa» (se vuoto, il pulsante porta alla pagina docente).
  - Per una tesi completata, `pdf` è il percorso di un file in `pdf/` (es. `pdf/2026-vitale-beyond-fuzzing.pdf`)
    oppure un link `https://` (es. al deposito d'ateneo); `codice` è un link `https://` facoltativo.
- `pdf/` – gli elaborati pubblicati con il consenso degli studenti.

Pubblicazione: Settings → Pages → Source «Deploy from a branch», branch `main`, cartella `/ (root)`, poi Save.
