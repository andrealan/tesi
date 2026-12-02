# Tesi con Andrea Lanzi

Sito statico (GitHub Pages) con le proposte di tesi disponibili, in inglese e italiano.
Le tesi in corso e completate sono tenute solo nella dashboard privata.

- `index.html` – la pagina; non serve modificarla per aggiornare i contenuti.
- `tesi.json` – i dati: `proposte` (da assegnare).
  - `email`: indirizzo mostrato in alto (se vuoto, compare il link alla pagina docente).
  - Ogni proposta ha `titolo`/`title_en`, `descrizione`/`description_en`, `prerequisiti`/`prerequisites_en`;
    le tesi orientate alla ricerca hanno `tipo: "Research"` e la domanda di ricerca in `domanda`/`question_en`.

Pubblicazione: Settings → Pages → Source «Deploy from a branch», branch `main`, cartella `/ (root)`, poi Save.
