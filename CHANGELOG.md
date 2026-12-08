# Changelog

All notable changes to Stint Compare. Newest first.
Ogni versione ha le note in inglese e in italiano.

<!--
HOW TO ADD A VERSION / COME AGGIUNGERE UNA VERSIONE
Copy the block below above the latest version, change the number and the date, write the changes.
The publishing script takes the text between "## [x.y.z]" and the next "## [" as the release notes.
Copia il blocco qui sotto sopra l'ultima versione, cambia numero e data, scrivi le novità.
The script adds "Verify your download" (SHA-256 of the zip + VirusTotal link) at the end of the version /
il riquadro "Verify your download" (SHA-256 dello zip + link VirusTotal) lo aggiunge lo script in fondo alla versione.

## [1.0.1] - 2026-12-01
### English
- ...
### Italiano
- ...
-->

## [1.3.2] - 2026-12-07
### English
- Stints of yours saved before 1.3.0 that started from the garage are read as started on new tyres at 100%, also in the Report for AI (the database and the session files don't need to be changed).
- Nothing is recorded while iRacing shows a replay: watching the replay after a race no longer adds stints. Each car's stint ends at the line under the chequered flag.
- Race overlay: a car that retired shows the laps it is really behind (from the laps it had done, or iRacing's results), not as many laps as you have driven.
- Settings > Overlay: two new choices for the race overlay, the order of the pit stop list (newest on top or at the bottom) and of the lap columns (newest lap on the left or on the right). The SimHub data contract (revision 13) passes both choices to the dashboard as `tyreStintsNewestFirst` and `lapColumnsNewestLeft`.
- Race pace chart: the position shown next to each driver ("P1") and the order of the list come from iRacing's official results, saved with the race, no longer worked out from the laps recorded. Races saved before this version show no position.
- Laps under yellow in a race: in COMPARE the lap delta shows "--" in yellow and is left out of the cumulative, which starts again from zero at the first green lap ("restart"), so a gap the caution wiped out (or a stop made under it) no longer counts. In the race overlay a lap column under yellow shows "--" in yellow for the other drivers and your time in yellow. Practice is unchanged. SimHub data contract revision 14: `lapColumnsCaution`.
- LAPS tab, average pace box: the laps left out are grouped by reason with ranges, e.g. "over 35 laps (left out for caution 1-2, 4-7; for restart 3, 8)".

### Italiano
- Gli stint tuoi salvati prima della 1.3.0 partiti dal garage vengono letti come partiti con gomme nuove al 100%, anche nel Report per AI (non serve modificare il database né i file di sessione).
- Mentre iRacing mostra un replay non viene registrato nulla: guardare il replay a fine gara non aggiunge più stint. Lo stint di ogni auto si chiude al traguardo sotto la bandiera a scacchi.
- Overlay di gara: un'auto ritirata mostra i giri di distacco reali (dai giri che aveva fatto, o dai risultati di iRacing), non tanti giri quanti ne hai fatti tu.
- Impostazioni > Overlay: due nuove scelte per l'overlay di gara, l'ordine dell'elenco delle soste (più recente in alto o in basso) e delle colonne dei giri (giro più recente a sinistra o a destra). Il contratto dati per SimHub (revisione 13) passa entrambe le scelte alla dashboard come `tyreStintsNewestFirst` e `lapColumnsNewestLeft`.
- Grafico del passo gara: la posizione accanto a ogni pilota ("P1") e l'ordine dell'elenco vengono dai risultati ufficiali di iRacing, salvati con la gara, e non sono più calcolati dai giri registrati. Le gare salvate prima di questa versione non mostrano la posizione.
- Giri in gialla in gara: nel CONFRONTO il delta del giro mostra "--" in giallo e non entra nel cumulativo, che riparte da zero al primo giro in verde ("ripartenza"): un distacco annullato dalla gialla (o da una sosta fatta durante la gialla) non conta più. Nell'overlay di gara una colonna di un giro in gialla mostra "--" in giallo per gli altri piloti e il tuo tempo in giallo. In prova non cambia nulla. Contratto dati SimHub revisione 14: `lapColumnsCaution`.
- Tab GIRI, box passo medio: i giri esclusi sono raggruppati per motivo con intervalli, ad esempio "su 35 giri (esclusi per caution 1-2, 4-7; per ripartenza 3, 8)".

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.3.2.zip`): `e9e1d8f53970453ef2dae9198d88f9d1fa413aefe23dcad462954726e19ff8a5`
- VirusTotal: https://www.virustotal.com/gui/file/e9e1d8f53970453ef2dae9198d88f9d1fa413aefe23dcad462954726e19ff8a5

## [1.3.1] - 2026-12-06
### English
- Tires tab: the inner-outer temperature difference ("Delta I-O") and the pressure's heat rise showed a text code instead of their label; fixed in all 5 languages.
- New up-to-date English user manual with screenshots: [docs/MANUAL.md](docs/MANUAL.md).

### Italiano
- Scheda Gomme: la differenza di temperatura interna-esterna ("Delta I-O") e l'incremento termico della pressione mostravano un codice al posto della scritta; corretto in tutte e 5 le lingue.
- Nuovo manuale d'uso in inglese aggiornato, con le schermate: [docs/MANUAL.md](docs/MANUAL.md).

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.3.1.zip`): `7c8aec85acd2e713955b4b5e29617a176c6d25cbaf8d7284f3d03915d9aeb85e`
- VirusTotal: https://www.virustotal.com/gui/file/7c8aec85acd2e713955b4b5e29617a176c6d25cbaf8d7284f3d03915d9aeb85e

## [1.3.0] - 2026-12-06
### English
- **PitWall inside Stint Compare**: a PitWall button at the top opens its own window, which starts the programs of your session in order (with the waits between them) and closes them in reverse order (politely first, then forced; extra processes first), with Stop to interrupt. Same logic as the stand-alone PitWall: include or exclude programs, drag to change the order, options per program (close at the end, close at once, wait, arguments, note), add programs from the Start menu and desktop shortcuts or by browsing, monitors as normal desktop or Surround through DisplayMagician.
- The list is kept in Documents\StintCompare\PitWall\programmi.json, in the same format as PitWall (the first time it is copied from Documents\PitWall, which is only read). Texts follow Stint Compare's language.
- A stint started from the garage (getting back into the car) always starts on new tyres at 100%: the pit box could still show the worn tyres of the run before, so a run stopped after a few laps and restarted looked like a stint on used tyres. The run before is marked as ended with all four tyres replaced.

### Italiano
- **PitWall dentro Stint Compare**: un tasto PitWall in alto apre la sua finestra, che avvia i programmi della sessione in ordine (con le attese tra uno e l'altro) e li chiude in ordine inverso (prima gentilmente, poi forzando; prima i processi extra), con Ferma per interrompere. Stessa logica del PitWall indipendente: includere o escludere i programmi, trascinarli per cambiare l'ordine, opzioni per programma (chiusura a fine sessione, chiusura immediata, attesa, argomenti, nota), aggiunta dai collegamenti del menu Start e del desktop o sfogliando, monitor come desktop normale o Surround tramite DisplayMagician.
- L'elenco sta in Documenti\StintCompare\PitWall\programmi.json, nello stesso formato di PitWall (la prima volta viene copiato da Documenti\PitWall, che viene solo letto). I testi seguono la lingua di Stint Compare.
- Uno stint che parte dal garage (rientrando in macchina) parte sempre con gomme nuove al 100%: il box poteva mostrare ancora le gomme consumate del giro prima, così una prova interrotta dopo pochi giri e ripartita sembrava uno stint con gomme usate. Lo stint precedente risulta chiuso con tutte e 4 le gomme sostituite.

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.3.0.zip`): `99d1a02f5b9a07c9a454ef753decb587d2ba85238b78524bd1a10c0abc62a55d`
- VirusTotal: https://www.virustotal.com/gui/file/99d1a02f5b9a07c9a454ef753decb587d2ba85238b78524bd1a10c0abc62a55d

## [1.2.0] - 2026-12-03
### English
- **Pace car on the track map**: during a caution in a race the overlay draws the track with the pace car (white "PC" marker) and your car (yellow marker with your number) over the lap columns of the standings, from when the pace car is on track until it goes back to the pits. A yellow asterisk next to TRACK says the track has a saved map.
- The map is made by itself on your PC: from the telemetry files iRacing saves (Documents\iRacing\telemetry, read while iRacing is closed, so your tracks have a map right away), or live from one of your clean laps (in the car, on track, no pits, no incidents). The best one is kept per track and layout, and made again when iRacing updates the track. No data downloaded, no third-party assets.
- Settings, its own section: switch the pace car map on or off, how many track maps are saved, a button to rebuild them and one to open their folder (Documents\StintCompare\TrackMaps; each file has the track's name).
- SimHub: the pace car, your car (with its number), the track outline, whether the option is on and whether the track has a saved map, for the dashboard. 
- Tyres changed at a stop: read from iRacing's pit service while the crew works and written as soon as you leave the box, on the stint that ended with the stop.

### Italiano
- **Pace car sulla mappa della pista**: durante una caution in gara l'overlay disegna la pista con la pace car (segnalino bianco "PC") e la tua macchina (segnalino giallo con il tuo numero) da quando la pace car è in pista finché rientra ai box. Un asterisco giallo accanto a PISTA indica che la pista ha una mappa salvata.
- La mappa si crea da sola sul tuo PC: dai file di telemetria che iRacing salva (Documenti\iRacing\telemetry, letti quando iRacing è chiuso, così le tue piste hanno subito la mappa), oppure in diretta con un tuo giro pulito (in macchina, in pista, senza box né incidenti). Viene tenuta la migliore per ogni pista e configurazione, e rifatta quando iRacing aggiorna la pista. Niente dati scaricati, nessun materiale di terzi.
- Impostazioni, in una sezione a parte: attivare o spegnere la mappa della pace car, quante mappe sono salvate, un tasto per rigenerarle e uno per aprire la loro cartella (Documenti\StintCompare\TrackMaps; ogni file ha il nome della pista).
- SimHub: pace car, la tua macchina (con il numero), contorno della pista, se l'opzione è attiva e se la pista ha una mappa salvata, per la dashboard. 
- Gomme cambiate ai box: lette dal servizio ai box di iRacing mentre la squadra lavora e scritte appena lasci il box.

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.2.0.zip`): `7374233ec3d74dd7a275dce1ff337095183545e326631296b7c42b088c29d39c`
- VirusTotal: https://www.virustotal.com/gui/file/7374233ec3d74dd7a275dce1ff337095183545e326631296b7c42b088c29d39c

## [1.1.1] - 2026-11-30
### English
- Tyres changed at a stop: the tyres changed start the next stint from 100%; a stale tread reading (the same as the previous stop) is no longer taken; going to the garage after the race no longer marks all tyres as changed.
- Tyres tab: the "on track (surface)" values only for practice, test and warm-up stints with live tyres on; they no longer carry over from an earlier session.
- Degradation: the fuel average of each block counts every lap (out-lap, slow and yellow laps too); the pace stays on the representative laps.
- Compare tab: tread left shown as B − A, green when A wore less, red when it wore more, amber when the same.
- Overlay: the wind circle no longer moves when the speed goes to two digits.
- The SimHub button blinks slowly when a newer dashboard is out.

### Italiano
- Gomme cambiate a una sosta: le gomme cambiate ripartono da 100% nello stint dopo; una lettura del battistrada vecchia (uguale alla sosta precedente) non viene più presa; andare al garage dopo la gara non segna più tutte le gomme come cambiate.
- Scheda Gomme: i valori "in pista (superficie)" solo per gli stint di prova, test e warmup con le temperature live attive; non restano più da una sessione precedente.
- Degrado: il consumo medio di carburante di ogni blocco conta tutti i giri (anche uscita dai box, giri lenti e in gialla); il passo resta sui giri rappresentativi.
- Scheda Confronto: battistrada rimasto mostrato come B − A, verde se A ha consumato meno, rosso se di più, ambra se uguale.
- Overlay: il cerchio del vento non si sposta più quando la velocità passa a due cifre.
- Il tasto SimHub lampeggia lentamente quando esce una dashboard più nuova.

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.1.1.zip`): `d8097c156af402d4b6aded79057638a4d9ddb15e02e1e79176d0909eb4d28a1a`
- VirusTotal: https://www.virustotal.com/gui/file/d8097c156af402d4b6aded79057638a4d9ddb15e02e1e79176d0909eb4d28a1a

## [1.1.0] - 2026-11-28
### English
- **SimHub dashboard**: a SimHub button at the top opens the page of "Stint Compare – SimHub Dashboard" and turns green when a newer dashboard is out; Settings > SimHub shows the version installed in SimHub and the latest published one (and whether it needs a newer Stint Compare). Also sky (`skies`) and rain (`rainPct`) for the dashboard (data contract revision 10).
- Laps tab: six boxes (best lap, ideal lap, last lap, average pace, standard deviation, fuel range); sky icon and rain % columns; "n/d" when the fuel of a lap is not known.
- Compare tab: boxes in the order best lap, average pace, consistency, fuel, tyre wear; tread left at the end of A and B for the 4 tyres (when both have it).
- Race pace: the chart only with the stints of one race; with stints of different sessions it is switched off with a note.
- Overlay: tyres above the comparison; the delta boxes show from the start; average of the cumulative = cumulative ÷ laps completed; it comes back in front of the game by itself every few seconds.
- Settings: link to the project page on GitHub.
- New option in Settings > SimHub: publish the live data for the Stint Compare plugin and dashboard in SimHub (off by default; local only, no network; never setup values). All the fields of the data contract (revision 8): laps of the stint, lap rows, reference, standings and nearby cars with names and iRating, last 5 laps, tyre stints, units and tyre colours; it keeps writing while iRacing is closed.
- Library: "Delete selected" and "Empty all" buttons; no row is highlighted by itself, so any click makes stint A.
- "Report for AI" button next to Overlay; the report never contains setup values.
- Setup saving now needs your consent (Settings), with a green/red notice on the Setup page.
- Discord button in the header.
- Tyres changed at a stop are shown tyre by tyre (4 sections, for cars that change single tyres), also for SimHub.
- Drivers are shown as "Surname F." everywhere; alternating row shades in the overlay lists and the Library.
- Lap chart: yellow, pit and race-start laps flattened to the average pace, with zoom. Sky and rain in the overlay.

### Italiano
- **Dashboard SimHub**: un tasto SimHub in alto apre la pagina di "Stint Compare – SimHub Dashboard" e diventa verde quando ne esce una versione più nuova; in Impostazioni > SimHub si vedono la versione installata in SimHub e l'ultima pubblicata (e se richiede uno Stint Compare più nuovo). In più cielo (`skies`) e pioggia (`rainPct`) per la dashboard (contratto dati revisione 10).
- Scheda Giri: sei riquadri (miglior giro, giro ideale, ultimo giro, passo medio, deviazione standard, autonomia); colonne con l'icona del cielo e la % di pioggia; "n/d" quando il consumo di un giro non è noto.
- Scheda Confronto: riquadri nell'ordine miglior giro, passo medio, consistenza, benzina, usura gomme; battistrada rimasto a fine stint di A e B per le 4 gomme (quando entrambi lo hanno).
- Passo gara: il grafico solo con gli stint di una stessa gara; con stint di sessioni diverse si spegne e spiega perché.
- Overlay: gomme sopra il confronto; i box dei delta si vedono da subito; media del cumulativo = cumulativo ÷ giri completati; torna da solo davanti al gioco ogni pochi secondi.
- Impostazioni: link alla pagina del progetto su GitHub.
- Nuova opzione in Impostazioni > SimHub: pubblica i dati in diretta per il plugin e la dashboard Stint Compare in SimHub (spenta di partenza; solo su questo PC, niente rete; mai valori del setup). Tutti i campi del contratto dati (revisione 8): giri dello stint, righe giro per giro, riferimento, classifica e auto vicine con nomi e iRating, ultimi 5 giri, stint gomme, unità e colori gomme; continua a scrivere anche con iRacing chiuso.
- Libreria: tasti "Elimina selezionati" e "Svuota tutto"; nessuna riga evidenziata da sola, così ogni clic rende lo stint A.
- Tasto "Report per AI" accanto a Overlay; il report non contiene mai i valori del setup.
- Il salvataggio del setup ora richiede il tuo consenso (Impostazioni), con un avviso verde/rosso nella pagina Setup.
- Tasto Discord in alto.
- Le gomme cambiate a una sosta si vedono una per una (4 sezioni, per le auto che le cambiano singolarmente), anche per SimHub.
- Piloti mostrati ovunque come "Cognome N."; righe a due tonalità negli elenchi dell'overlay e in Libreria.
- Grafico giri: giri in gialla, ai box e di partenza appiattiti al passo medio, con zoom. Cielo e pioggia nell'overlay.

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.1.0.zip`): `c29fca6023d8299b05da0b850027ac1ad8a81d4c499e13130db787c9ac79cd83`
- VirusTotal: https://www.virustotal.com/gui/file/c29fca6023d8299b05da0b850027ac1ad8a81d4c499e13130db787c9ac79cd83

## [1.0.0] - 2026-11-23
### English
- First public release of Stint Compare.
- Automatic recording of every lap, yours and the opponents', with sectors, weather, traffic and pit stops.
- Overlay for VR and monitors: live comparison, tyre temperatures, race grid, gaps; it steps aside by itself in the garage.
- Tyres, degradation with end-of-stint briefing, stint comparison, race pace, setup comparison.
- Report for Claude ready to analyse.

### Italiano
- Prima versione pubblica di Stint Compare.
- Registrazione automatica di tutti i giri, tuoi e degli avversari, con settori, meteo, traffico e soste.
- Overlay per VR e monitor: confronto in diretta, temperature gomme, griglia di gara, distacchi; nel garage si fa da parte da solo.
- Gomme, degrado con briefing di fine stint, confronto tra stint, passo gara, confronto setup.
- Report per Claude pronto da analizzare.

### Verify your download / Verifica il download
- SHA-256 (`StintCompare-1.0.0.zip`): `6b70aa9e20d1520792e89578f97138849d377c629ee61e19ddb901f48a1b5dd3`
- VirusTotal: https://www.virustotal.com/gui/file/6b70aa9e20d1520792e89578f97138849d377c629ee61e19ddb901f48a1b5dd3

