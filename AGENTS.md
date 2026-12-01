# Istruzioni per gli agenti

## Riuso rapido: cosa c'è in questa repository

Due attività narrative e letterarie collegate.

**Da recuperare o valutare:** `engine.js` (C01): derivazione Epica; `comunita-app.js`, `ar.js` (C02–C04,C11): localizzazione e shell; `epica-app.js` (C06–C08): player, quiz e collegamento in sola lettura tra attività; `comunita-map.js`, `epica-arte.js` (C05,C09): visualizzazioni sociali.

**Da non copiare / limiti:** Non duplicare EpicaEngine come nuovo core; non confondere slide e simulazione. Non trasferire dati fra unità senza validazione, né regex di traduzione come sistema universale.

**Inventario completo:** [docs/COMPONENTI-RIUTILIZZABILI.md](docs/COMPONENTI-RIUTILIZZABILI.md). Gli ID rimandano alle voci con percorsi, API, dipendenze, applicazioni e priorità. Leggere il sorgente e i test al commit scelto prima di importare; questo indice è autosufficiente e non richiede altri cataloghi.

## Controllo di riuso prima dell'implementazione

Prima di un nuovo gioco, di un cambio di motore o di una funzionalità riutilizzabile, leggere [l'inventario locale](docs/COMPONENTI-RIUTILIZZABILI.md). Consultare il sorgente e i test dei candidati, non solo il nome della repository o il README. Registrare in `docs/DECISIONE-RIUSO.md` o in un ADR equivalente: requisiti e ciclo utente, repo/percorso/commit dei candidati, comportamento da preservare, lacune, licenze, decisione motivata (riuso/adattamento/estensione/nuovo), prove e limiti. Non inserire riferimenti privati o dati riservati in documenti pubblici.

Per giochi gestionali, confrontare [Mappa del Feudo](https://github.com/halmob01/sito-feudo) come riferimento di game design e [il kit Laika](https://github.com/halmob01/laika/blob/main/docs/CREARE-UN-GIOCO.md) come candidato infrastrutturale. Un motore narrativo a scene non sostituisce un ciclo gestionale ricorrente. Per un seguito, verificare parità delle meccaniche e un prototipo verticale prima di estendere i contenuti. Test di correttezza, numero di percorsi o bot non sostituiscono il collaudo con utenti. Le regole locali e le decisioni approvate restano vincolanti; questo controllo non autorizza modifiche al gioco o al canone.
