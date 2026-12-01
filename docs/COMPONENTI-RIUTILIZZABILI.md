# Inventario dei componenti riutilizzabili — Linguaggio e comunità

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario di riuso trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Due attività collegate, una narrativa e una sull'epica. Il motore narrativo è derivato da epica-romanzo, non un nuovo motore gestionale. Separare le componenti trasferibili dalla lunga sequenza di schermate tematiche.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, alla documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| C01 | [engine.js](../engine.js) | validateStory, select, advance, rewind, restore, recap | Motore di scena e decisione, delta, rewind e replay | Racconto a bivi e riflessione | P/B: import da Epica; scegliere una fonte canonica, non moltiplicare copie |
| C02 | [comunita-app.js](../comunita-app.js) | localizeStory, translateUI | Selezione lingua e localizzazione del contenuto e UI | Interfaccia bilingue per studenti L2 | E/A: ar.js e DOM; evitare sostituzione di HTML tramite regex, usare chiavi e parametri |
| C03 | [comunita-app.js](../comunita-app.js) | save, load, clear, back, sceneProgress | Salvataggio locale e cronologia | Progressione e ripresa | E/B: engine e ID stabili; separare preferenze e stato |
| C04 | [comunita-app.js](../comunita-app.js) | hud, context, decision, outcome, ending, prologue | Indicatori e feedback di scena, decisioni su comunità | Simulazioni di convenzioni e cooperazione | E/B: UI specifica; ridurre passaggi e testi, non per gestionali |
| C05 | [comunita-map.js](../comunita-map.js) | town, network, speech, exchange, assembly, memory, markup | SVG di comunità e rete, illustrazioni di concetti | Visualizzare relazioni sociali e memoria | E/B: estrarre simboli/binding, verificare epoca e diritti |
| C06 | [epica-app.js](../epica-app.js) | build, renderSlide, drawerHtml, progress, go, canAdvance | Player slide, capitoli, navigazione condizionata | Percorsi brevi consultabili e indice per lezione | E/B: dipende da epica-dati.js, arte e DOM; non usare 55 schermate come obiettivo |
| C07 | [epica-app.js](../epica-app.js) | optionButtons, feedbackFor, scoreItems | Tentativi, feedback, punteggio dei soli item verificabili | Micro-quiz durante una lezione | E/A: isolare funzioni e ordine stabile; punteggio locale non valutativo |
| C08 | [epica-app.js](../epica-app.js) | readA1, a1Choice | Lettura in sola lettura delle scelte della prima attività | Connessione fra unità, personalizzazione di esempi | E/A: validare schema, ID e consenso; nessuna scrittura incrociata |
| C09 | [epica-arte.js](../epica-arte.js) | mappa, rete, markup | Mappe, relazioni fra domande, emblemi e SVG | Reti concettuali, confronto di tradizioni | E/B: provenienza coste Natural Earth dichiarata nel README, verificare asset e fonti |
| C10 | [epica-dati.js](../epica-dati.js) | EpicaDati | Banca di contenuti, storie e slide | Template per itinerari letterari interculturali | D/B: testi e domande specifici, audit semantico e traduzioni |
| C11 | [ar.js](../ar.js) | Dati arabi | Traduzioni di scene e UI | Dizionari bilingui per didattica | D/B: testo specifico; estrarre modello di localizzazione, non dizionario intero |

## Adozione

Per riuso: privilegiare il ponte fra attività tramite lettura validata in sola lettura e il modello di verifica locale. La struttura narrativa non sostituisce il motore a turni di Laika. Non introdurre classifica o telemetria di default.

## Limiti e manutenzione

Analisi statica di sorgenti e documentazione selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
