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
