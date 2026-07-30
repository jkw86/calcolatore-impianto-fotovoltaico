# Calcolatore Fotovoltaico + Accumulo

App web (un solo file, `index.html`) per stimare la convenienza di un impianto fotovoltaico con accumulo.
Gestione di più falde del tetto, produzione stimabile con PVGIS, risultati dal vivo (payback, guadagno, TIR, VAN, copertura rata), grafici. Funziona offline e su smartphone.

## Nota su PVGIS
Il tasto “Calcola con PVGIS” può essere bloccato dal browser (regole CORS del sito PVGIS), sia da file locale sia online.
In quel caso l'app apre PVGIS con i parametri della falda: copia il risultato e incollalo nell'app, che estrae da sola la produzione. Questo metodo funziona sempre.
