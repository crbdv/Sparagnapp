# Sparagnapp

*Sparagno* in napoletano è il risparmio.


Web app personale per il budget mensile: entrate e uscite per mese, accantonamenti, scenari "cosa succede se" e una dashboard con l'andamento del patrimonio.

Un solo `index.html`, senza build e senza dipendenze. I dati restano nel browser (localStorage): nessun server, nessun account.

## Pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (es. `sparagnapp`).
2. Carica tutti i file di questa cartella nella radice del repository (*Add file → Upload files*).
3. *Settings → Pages* → **Source: Deploy from a branch**, branch `main`, cartella `/ (root)` → *Save*.
4. Dopo un paio di minuti l'app è su `https://<utente>.github.io/sparagnapp/`.

Sul telefono: apri l'indirizzo e scegli *Aggiungi a schermata Home* per usarla come un'app.

## Dati e privacy

- I dati sono salvati solo nel browser in cui usi l'app. Telefono e PC hanno dati separati.
- Per spostarli o metterli al sicuro: *Impostazioni → Esporta file* (o *Copia negli appunti*), poi *Importa* sull'altro dispositivo.
- **Non caricare i backup `.json` nel repository**: con GitHub Pages il repository è pubblico. Il `.gitignore` li esclude se usi git.
- Svuotare i dati del browser cancella anche il budget: esporta un backup ogni tanto.

## Come funziona

- **Mesi**: ogni mese riparte dal precedente. Le voci "Ricorrente" vengono copiate, quelle "Solo questo mese" no. A fine mese inserisci il saldo reale del conto e chiudi il mese: diventa il saldo iniziale del successivo.
- **Accantonamenti**: obiettivo + scadenza, l'app suggerisce la quota mensile. Quando paghi la spesa, nella voce scegli "da: nome fondo".
- **Scenari**: fino a 3 versioni del budget a confronto, con proiezione a 24 mesi. "Usa come budget di …" crea il mese successivo dallo scenario.

## Movimenti reali con un assistente AI

A fine mese, per confrontare il budget con quanto hai speso davvero:

1. Scarica dal sito della banca la lista movimenti del mese (Excel, CSV o PDF).
2. In Sparagnapp, nella pagina del mese: **Movimenti reali → Scarica pacchetto**. Il pacchetto contiene le tue voci, le regole e gli esempi dei mesi passati.
3. Manda entrambi i file a un assistente AI (Muse, Claude, ChatGPT…). Ti restituisce `sparagnapp-AAAA-MM.csv`.
4. In Sparagnapp: **Movimenti reali → Scegli file**, controlla i casi segnalati e conferma.
5. Nel mese compare "Com'è andata davvero": previsto contro reale per ogni voce, spese non previste, risparmio reale e quadratura col saldo.

Il pacchetto è autoesplicativo: qualunque assistente capisce cosa fare leggendolo. Per Muse c'è anche un file di istruzioni permanenti da dargli una volta.

## Saldo certificato dalla banca

Ogni tanto confronta il saldo di Sparagnapp con quello vero della banca: nella pagina del mese, sotto **Saldo di fine mese → Certifica con il saldo della banca**, scegli il giorno e scrivi il saldo. Va bene qualsiasi fonte e qualsiasi giorno: un estratto conto (mensile, trimestrale, annuale) oppure il saldo che vedi oggi nell'app della banca. Si può fare anche a mese già chiuso.

- Quel saldo diventa un punto fermo: i giorni e i mesi successivi ripartono da lì (saldo della banca + movimenti dopo quella data).
- Se il saldo calcolato non coincide, Sparagnapp mostra la differenza e ti fa scegliere: correggere il saldo di partenza (se era sbagliato) oppure aggiungere una rettifica (se mancano dei movimenti).
- In **Impostazioni** scegli ogni quanto ricevere il promemoria (ogni mese, 2, 3, 6 mesi, ogni anno o mai). In Panoramica vedi l'ultimo saldo certificato e il promemoria quando è il momento.
