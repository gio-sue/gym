# Gym – regole tecniche

App personale per registrare allenamenti: PWA in JavaScript semplice, senza librerie e senza build. Testi, commenti e commit in italiano.

## Questo repository è pubblico
- Mai dati personali o clinici, né nei file né nei messaggi di commit, nei nomi dei rami o nelle pull request. Vale anche per nomi, esempi e dati di prova: usare valori inventati.
- Mai token, chiavi, indirizzo del ponte (`…/exec`) o ID di fogli.
- Mai backup (`gym-backup-….json`), export `.csv`, brief o mockup.

## Struttura
- `index.html`: pagina e stili.
- `app.js`: tutta la logica. I dati stanno in IndexedDB; ogni modifica passa da `salva()`, che la mette in coda per l'invio.
- `sw.js`: service worker, copia dei file per l'uso senza rete.
- `manifest.webmanifest`, `icons/`: installazione sul telefono.
- `fonts/`: carattere Figtree salvato nell'app, per l'uso senza rete (licenza in `fonts/OFL.txt`).
- `apps-script/Code.gs`: il ponte verso il foglio Google. Qui c'è solo il sorgente: gira in Apps Script.
- `README.md`: guida all'installazione e all'uso.

## Regole
- **Versione:** a ogni modifica di un file servito dall'app aumentare lo stesso numero in `VERSIONE_APP` (`app.js`) e `VERSIONE` (`sw.js`, `gym-vN`). Senza, i telefoni non segnalano l'aggiornamento.
- Un file nuovo che serve all'app va aggiunto anche all'elenco `FILE` di `sw.js`.
- **Ponte:** se cambia `Code.gs`, aumentare `VERSIONE_PONTE` e scrivere nella pull request che va ripubblicato a mano (passi nel README, «Aggiornare il ponte senza cambiare indirizzo»). Il merge non lo aggiorna. L'app deve continuare a funzionare con il ponte precedente.
- **Colonne del foglio:** `COLONNE` in `app.js` è il contratto con il foglio. Non rinominare né riordinare; colonne nuove solo in fondo. Le righe non si cancellano: `eliminato` passa a `sì`.
- `DiarioCampi` e `Farmaci` sono in sola lettura per l'app.
- L'app registra e mostra soltanto: niente soglie, semafori, consigli o progressioni automatiche.
- Il token sta solo nelle Proprietà script (`GYM_TOKEN`) e nel telefono; viaggia nel corpo delle richieste, mai nell'URL o nei log.

## Prove prima della pull request
1. `node --check app.js` e `node --check sw.js`.
2. `python3 -m http.server`, poi aprire l'app a 360 px di larghezza: nessun errore in console, le cinque voci della barra si aprono.
3. Ricaricare senza rete: l'app si apre ancora.
4. Provare la funzione cambiata. Se tocca dati o sincronizzazione: la modifica resta dopo la chiusura e lo stesso invio ripetuto non crea doppioni. Usare un ponte finto, mai il foglio vero.
5. Rileggere il diff cercando dati personali e chiavi.

## Pubblicazione
GitHub Pages pubblica `main`. Ogni modifica passa da una pull request approvata dal proprietario; niente push diretti su `main`.
