# In Cucina con Paolo — istruzioni per Claude Code

App ricettario personale di Paolo, marchio **GPverse**. PWA pubblicata su GitHub Pages:
https://galimbertip.github.io/InCucinaConPaolo/ (repo `galimbertip/InCucinaConPaolo`, branch `main`).
Paolo la usa da telefono Android (Chrome, installata come app) e dal PC mentre cucina.
Parla con Paolo in **italiano**, in modo semplice: non è uno sviluppatore, vuole il risultato funzionante.

## Convenzioni (sempre)
- **Versione V.major.minor.patch**, visibile nell'app e nel codice. A ogni rilascio:
  1. `APP_VERSION` in `index.html`
  2. nuova voce in cima a `CHANGELOG` (`{ v, d: '27 dicembre 2026', items: [...] }`, frasi semplici in italiano, dal punto di vista di chi usa l'app)
  3. riga nel commento di testa di `index.html` (cronologia versioni)
  4. nome cache in `sw.js` (`incucina-vX.Y.Z`)
  5. `version.json` = `{version, date, items}` presi dalla prima voce del CHANGELOG (lo legge "Cerca aggiornamenti")
  6. `README.md` se cambiano le funzioni
- All'avvio, se la versione è nuova, l'app mostra "Novità" con le voci del changelog.
- Date e ore sempre in formato italiano (es. "27 dicembre 2026", "09:30"), mai inglese.
- Tema e firma GPverse (logo in `icons/`, "GPVERSE" nell'intestazione) da mantenere.
- App leggera: un solo `index.html` in JavaScript vanilla, niente framework né build.
- Pubblicare = commit + push su `main` (GitHub Pages si aggiorna da solo in ~1 minuto). Paolo vuole che le
  nuove versioni vengano pubblicate direttamente, poi gli si spiega cosa è cambiato e come aggiornare
  (Altro → "Cerca aggiornamenti", oppure chiudere e riaprire l'app).
- Non mettere mai l'email di Paolo nei comandi o in servizi esterni. Per i commit:
  `git config user.email "$(git log -1 --format=%ae)"` e `git config user.name "$(git log -1 --format=%an)"`.

## File
- `index.html` — tutta l'app (HTML + CSS + JS, ~4600 righe). Router a hash (`#/`, `#/spesa`, `#/r/<id>`, `#/impostazioni`…), azioni dei pulsanti nella mappa `ACT` (attributo `data-act`).
- `sw.js` — service worker network-first. Attenzione: tutte le app GPverse stanno su galimbertip.github.io e
  condividono le cache: cancellare solo le cache `incucina-*` (fix v1.14.1).
- `manifest.webmanifest` (con `share_target` per condividere link all'app), `icons/`, `version.json`, `README.md`.

## Architettura in breve
- **Dati locali**: IndexedDB `incucina` / store `recipes` (oggetto `DB`); impostazioni in localStorage con prefisso `ic_` (`settings.get/set`).
- **Formato ricetta**: `normalizeRecipe()` — servings, times, components→ingredients `{qty,unit,name,prep,optional}`, phases→steps, critical, source, log. Dosi dinamiche per numero di persone.
- **AI**: Google Gemini REST con la chiave gratuita di Paolo (`gemini_key`). Il motore sceglie il modello per compito
  (`task:'light'` preferisce Flash-Lite, `task:'heavy'` per i video), riconosce la quota giornaliera esaurita (429),
  salta i modelli lenti, fa chiamate in parallelo dopo 15 s, scadenza 90 s, stato visibile in `.loadstatus`.
  Il piano gratuito di Google cambia spesso: se le ricerche diventano lente o falliscono, controllare prima i modelli disponibili.
- `reconcileDoses` ricontrolla le dosi date dall'AI sul testo originale.
- **Nutrizionista**, allergeni UE, sostituzioni per intolleranze (`SUBS_RULES`, `subsFor`), esigenze di casa e per ricetta.
- **Cosa cucino?** (wizard adattivo `WZ_DETAILS`, `WZ_COOK`, `wzSteps`), **Svuota frigo**, **Scansiona** (BarcodeDetector + Open Food Facts), badge kcal/costo.
- **PDF**: `openPrintDialog` → `makeRecipePdf` (jsPDF in `lib/jspdf.umd.min.js`, caricato solo quando serve) → `pdfReady` (condividi/scarica/apri). Non usare `window.print()` come via principale: su Android con l'app installata salva PDF da 0 byte. `printRecipe` resta come "Stampa direttamente". **Le mie modifiche**: `r.mods = [{id,t,text,ref}]` con ref `''`, `i:<ingId>` o `s:<stepId>`.
- **Foto dei passaggi all'import**: `pageStepImages` + `attachStepPhotos` (abbinamento per parole in comune).
- **Esigenze**: le sostituzioni dell'AI passano per `aiNeedKey` e le note `needsOk` per `cleanNeedsOk`, così compaiono solo le esigenze scelte.
- **Lista della spesa**: `Shop`, `buildShopList()` (quantità sommate, reparti `SHOP_AISLES`), "Chiudi la spesa" (`shopClose`).
- **Sincronizzazione** (`Cloud`): Firebase progetto `benzinapp-f4763` (lo stesso di GalleggiApp/BenzinApp), accesso Google,
  SDK 10.12.0 caricato con `import()` da gstatic. Percorsi: `users/{uid}/incucina_recipes/{id}`, `incucina_photos/{id__slot}`,
  `incucina_meta/state`. Vince la modifica più recente (`syncAt`), cancellazioni con `{deleted:true}`.
- **Lista unica con GalleggiApp** (`Gal`): le voci da comprare vengono scritte in `users/{uid}/shopping/ic_<hash>` nel formato di
  GalleggiApp `{id,name,qty,aisle,done,createdAt,src:'incucina'}`; spunte e "Ho finito la spesa" di GalleggiApp tornano qui.
  GalleggiApp (repo `galimbertip/GalleggiApp`) **non va modificata** da qui.

## Test
Non c'è una suite nel repo. Si testa con Playwright (Chromium) servendo la cartella con `python3 -m http.server`,
simulando Gemini/Open Food Facts con `page.route` e Firebase con moduli finti al posto degli URL gstatic
(store in memoria con `collection/doc/setDoc/deleteDoc/getDoc/onSnapshot` e un `onAuthStateChanged` che restituisce un utente finto).
Prima di pubblicare: controllo sintassi dello script, prova del flusso toccato, screenshot a 400 px di larghezza (telefono).

## Prima volta su una cartella senza git
Se la cartella non è ancora un repository (manca `.git`), collegala a GitHub prima di lavorare:
`git init -b main && git remote add origin https://github.com/galimbertip/InCucinaConPaolo.git && git fetch origin && git reset origin/main`
(i file restano come sono; poi `git status` deve risultare pulito). Prima di ogni modifica: `git pull --rebase`.
