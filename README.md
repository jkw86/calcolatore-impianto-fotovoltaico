# Calcolatore Fotovoltaico + Accumulo

App web (un solo file, `index.html`) per stimare la convenienza di un impianto fotovoltaico con accumulo.
Gestione di più falde del tetto, produzione stimabile con PVGIS, risultati dal vivo (payback, guadagno, TIR, VAN, copertura rata), grafici. Funziona offline e su smartphone.

## Come pubblicarla online (GitHub Pages) — ~5 minuti
1. Vai su https://github.com e accedi (crea un account gratuito se non ce l'hai).
2. In alto a destra: **+ → New repository**. Nome, es. `calcolatore-fotovoltaico`. Metti **Public**. **Create repository**.
3. Nella pagina del repo vuoto clicca **“uploading an existing file”** e trascina il file **`index.html`** (e volendo questo `README.md`). In fondo premi **Commit changes**.
4. Vai su **Settings → Pages**. In **Source** scegli **Deploy from a branch**, Branch **main** e cartella **/ (root)**. **Save**.
5. Attendi 1–2 minuti: comparirà l'indirizzo pubblico, del tipo:
   `https://TUO-UTENTE.github.io/calcolatore-fotovoltaico/`
6. Apri quel link. Su **Android**: menu di Chrome → **Installa app / Aggiungi a schermata Home** → avrai l'icona come un'app.

## Nota su PVGIS
Il tasto “Calcola con PVGIS” può essere bloccato dal browser (regole CORS del sito PVGIS), sia da file locale sia online.
In quel caso l'app apre PVGIS con i parametri della falda: copia il risultato e incollalo nell'app, che estrae da sola la produzione. Questo metodo funziona sempre.
