FIX 2 - ERRORE "Unexpected token '<'"

Questo errore significa che la fetch sta ricevendo HTML invece di JSON.
Di solito succede perché:
1) le Netlify Functions non sono state pubblicate
2) una redirect sta mandando /.netlify/functions/* su index.html
3) il deploy usa una root sbagliata

Questa versione aggiunge una regola esplicita per NON riscrivere le route delle funzioni.

COME USARLA:
1. Estrai questo ZIP
2. Caricalo su GitHub
3. Su Netlify fai Import from Git
4. Dopo il deploy apri:
   /.netlify/functions/matches?competition=SA&date=2026-03-18
   Se vedi JSON, è tutto ok.
5. Poi apri l'app normale.

SE ANCORA NON VA:
- Netlify > Site configuration > Build & deploy
  Base directory: vuota
  Publish directory: .
  Functions directory: netlify/functions
- Poi fai Clear cache and deploy site
