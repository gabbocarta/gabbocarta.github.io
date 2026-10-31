# Sito personale — istruzioni

Il sito è un'unica pagina (`index.html`) con il CSS incluso. Non serve installare nulla:
GitHub Pages pubblica i file così come sono.

## Contenuto della cartella

| File | Cosa è |
|---|---|
| `index.html` | La pagina del sito. Tutto il testo è qui. |
| `photo.jpg` | La tua foto. Sostituisci il segnaposto con una foto quadrata (es. 600×600 px), stesso nome. |
| `cv.pdf` | Il tuo CV. **Manca**: aggiungilo con questo nome esatto. |
| `papers/` | Cartella per i PDF dei paper (es. `papers/veicoli.pdf`). |

## Pubblicare su GitHub Pages (una volta sola)

1. Crea un account su <https://github.com> se non lo hai (gratuito).
2. In alto a destra, **+ → New repository**.
   - Nome: `TUOUSERNAME.github.io` (esattamente il tuo username, seguito da `.github.io`).
   - Lascia **Public**. Non spuntare nulla. **Create repository**.
3. Nella pagina del repository vuoto, clicca **uploading an existing file**.
   Trascina `index.html`, `photo.jpg`, `cv.pdf` e la cartella `papers` (non il `README.md`, non serve).
   In fondo, **Commit changes**.
4. Vai in **Settings → Pages** (menu a sinistra). Sotto *Build and deployment*:
   Source = **Deploy from a branch**, Branch = **main**, cartella **/ (root)**. **Save**.
5. Dopo 1–2 minuti il sito è online su `https://TUOUSERNAME.github.io`.

## Aggiornare il sito

- Apri `index.html` su GitHub, clicca l'icona della matita (Edit), modifica, **Commit changes**.
  Il sito si aggiorna da solo in un minuto.
- Per aggiungere un paper: copia un blocco `<li class="paper"> … </li>` e cambia titolo,
  autori, link e abstract. Per togliere l'abstract, cancella il blocco `<details> … </details>`.
- Per un nuovo PDF: caricalo in `papers/` (Add file → Upload files) e linkalo con
  `href="papers/nomefile.pdf"`.
- Ricorda di aggiornare la riga "Last updated" in fondo alla pagina.

## Dominio personalizzato (opzionale)

Se compri un dominio (es. `nomecognome.com`), in **Settings → Pages → Custom domain**
inserisci il dominio e, dal pannello del registrar, aggiungi un record `CNAME` che punta a
`TUOUSERNAME.github.io`. GitHub mette l'HTTPS automaticamente.
