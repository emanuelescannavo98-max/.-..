# POTENZIALE TRUE APP — INSTALLABILE DIRETTAMENTE

Questa versione mantiene l'app esistente e aggiunge un flusso di installazione PWA esplicito.

## Importante
La vera installazione richiede che l'app sia aperta da un indirizzo **HTTPS** (per esempio GitHub Pages). Un file ZIP o `file://` non può diventare una PWA installata.

Dopo la pubblicazione:
1. Apri l'URL HTTPS di POTENZIALE in Chrome Android.
2. Se Chrome rende disponibile l'installazione, comparirà il pulsante **⬇️ Installa app** nell'app.
3. Se il pulsante non è disponibile, apri `⋮` in Chrome e usa **Installa app** / **Aggiungi alla schermata Home**.

Se Chrome non mostra nessuna delle due opzioni, il problema è nella pubblicazione/serving della pagina (HTTPS, manifest o Service Worker), non nelle funzioni dell'app.

## Correzione impostazioni
La schermata Impostazioni è ora completamente scrollabile su Android e tutti i controlli sono accessibili.
