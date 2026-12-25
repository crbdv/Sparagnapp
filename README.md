# Sparagnapp

*Sparagno* in napoletano è il risparmio.


Web app personale per il budget mensile: entrate e uscite per mese, accantonamenti, scenari "cosa succede se" e una dashboard con l'andamento del saldo disponibile.

Un solo `index.html`, senza build e senza dipendenze. I dati restano nel browser (localStorage): nessun server, nessun account.

## Pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (es. `sparagnapp`).
2. Carica tutti i file di questa cartella nella radice del repository (*Add file → Upload files*).
3. *Settings → Pages* → **Source: Deploy from a branch**, branch `main`, cartella `/ (root)` → *Save*.
4. Dopo un paio di minuti l'app è su `https://<utente>.github.io/sparagnapp/`.

Sul telefono: apri l'indirizzo e scegli *Aggiungi a schermata Home* per usarla come un'app.

## Dati e privacy

- I dati sono salvati nel browser in cui usi l'app. Telefono e PC restano separati, a meno di attivare la sincronizzazione (vedi sotto o Impostazioni).
- Per spostarli o metterli al sicuro: *Impostazioni → Esporta file* (o *Copia negli appunti*), poi *Importa* sull'altro dispositivo.
- **Non caricare i backup `.json` nel repository**: con GitHub Pages il repository è pubblico. Il `.gitignore` li esclude se usi git.
- Svuotare i dati del browser cancella anche il budget: esporta un backup ogni tanto.

## Come funziona

- **Mesi**: ogni mese riparte dal precedente. Le voci "Ricorrente" vengono copiate, quelle "Solo questo mese" no. Il saldo di fine mese diventa quello iniziale del successivo.
- **Aggiornamenti**: all'apertura l'app controlla se online c'è una versione più nuova e si aggiorna da sola, senza toccare i dati.
- **Sincronizzazione** (facoltativa): i dati stanno in un solo file, `sparagnapp.json`, in un tuo repo GitHub **privato**. Il file è cifrato con la tua password (AES-256-GCM, chiave PBKDF2-SHA256) prima di uscire dal dispositivo.
  1. In Impostazioni → Sincronizza i dispositivi crea il repo privato e una chiave *fine-grained* limitata a quel repo, con *Contents: Read and write*.
  2. Incolla la chiave, scegli una password e tocca Collega.
  3. Sugli altri dispositivi apri l'app, tocca *Recupera i miei dati*, incolla il codice copiato dal primo e scrivi la password. Senza l'altro dispositivo puoi usare una nuova chiave.

  Le modifiche fatte su dispositivi diversi vengono unite; se riguardano la stessa voce, l'app chiede quale tenere. La chiave resta nel browser di ogni dispositivo e non finisce nei backup. Non mettere mai i dati in questo repo, che è pubblico.
- **Tema**: in Impostazioni scegli Automatico (segue il dispositivo), Chiaro o Scuro. La scelta vale per il dispositivo.
- **Accantonamenti**: obiettivo + scadenza, l'app suggerisce la quota mensile. I soldi accantonati escono dal conto e contano come uscita: non fanno parte del saldo. Quando paghi la spesa, nella voce scegli "da: nome fondo".
- **Scenari**: fino a 3 versioni del budget a confronto, con proiezione a 24 mesi. "Usa come budget di …" crea il mese successivo dallo scenario.

## Movimenti reali con un assistente AI

A fine mese, per confrontare il budget con quanto hai speso davvero:

1. Scarica dal sito della banca la lista movimenti del mese (Excel, CSV o PDF).
2. In Sparagnapp, nella pagina del mese: **Movimenti reali → Scarica pacchetto**. Il pacchetto contiene le tue voci, le regole e gli esempi dei mesi passati.
3. Manda entrambi i file a un assistente AI (Muse, Claude, ChatGPT…). Ti restituisce `sparagnapp-AAAA-MM.csv`.
4. In Sparagnapp: **Movimenti reali → Scegli file**, controlla i casi segnalati e conferma.
5. Nel mese compare "Com'è andata": previsto contro reale per ogni voce, spese non previste, risparmio reale e quadratura col saldo.

Il pacchetto è autoesplicativo: qualunque assistente capisce cosa fare leggendolo. Per Muse c'è anche un file di istruzioni permanenti da dargli una volta.

## Saldo di fine mese: Previsto → Reale → Verificato

Ogni mese ha un solo saldo, con un'etichetta che dice quanto è affidabile:

- **Previsto**: calcolato dal budget.
- **Reale** (o **In corso** se il mese non è finito): calcolato dai movimenti importati.
- **✓ Verificato**: confermato con la banca. Nella pagina del mese, card **Saldo disponibile → Verifica con la banca**, scegli il giorno e scrivi il saldo. Va bene qualsiasi giorno e qualsiasi fonte (estratto conto o app della banca), anche a mese passato.

Un saldo verificato è un punto fermo: i mesi dopo ripartono da lì. Se non torna con i movimenti, Sparagnapp mostra la differenza e ti fa scegliere se correggere il saldo di partenza o aggiungere una rettifica. In **Impostazioni** scegli ogni quanto ricevere il promemoria; in Panoramica compare un avviso quando è il momento.
