# Finanza Papà e Mamma

Tool web di finanza familiare: inserimento manuale delle spese e report annuale.
Online su https://finanza-papa-mamma.netlify.app

## Com'è fatto
- **Tutto in un file: `index.html`** (HTML + CSS + JavaScript, nessun framework, nessuna build).
- **Dati su Supabase** (progetto `tpfcrvtwwdituugdvurc`, account di Fabio). La pagina parla
  direttamente con le API REST di Supabase usando la libreria `supabase-js` da CDN.
- **Login con Google** tramite Supabase Auth. Chi può leggere/scrivere lo decide la RLS sul
  database, confrontando l'email dell'utente con la tabella `accessi_consentiti`.
  La chiave `sb_publishable_…` nel file è pubblica per progetto: non è un segreto.
- **Due ambiti**: "casa" (tabelle `transazioni`, `categorie1`, `categorie2`, `soggetti`) e
  "Laura" (stesse tabelle con suffisso `_laura`). Si cambia dalla barra in alto.

## Deploy
Netlify è collegato a questo repository: ogni commit su `main` va online in automatico
(nessun comando da lanciare). Ogni pull request genera un'anteprima con un link dedicato.

Le anteprime possono essere usate per verificare le modifiche prima del merge, incluso il flusso di accesso Google.

Flusso consigliato per le modifiche (anche fatte con Claude o ChatGPT):
1. lavorare su un branch, non direttamente su `main`;
2. aprire una pull request e provare l'anteprima di Netlify;
3. se funziona, fare merge su `main`.

## Regole per chi modifica il codice (persone o AI)
- Non introdurre build, framework o dipendenze npm: deve restare un file statico.
- Le modifiche allo schema del database si fanno su Supabase, non qui; se una modifica
  al codice richiede colonne/tabelle nuove, vanno create prima sul database.
- Non mettere mai nel file chiavi `service_role` o altri segreti.
