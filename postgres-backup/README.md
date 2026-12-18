# PostgreSQL Daily Backup to Drive

Workflow N8N che esegue ogni giorno alle **00:00 (Asia/Dubai)** il backup dei database PostgreSQL `mtrack`, `myinves`, `incubator` e `cescalab`, caricando i dump su Google Drive.

## Funzionamento

All'avvio il workflow cerca una cartella `YYYY-MM` dentro `homelab-backups` e la crea se non esiste. Tutti i dump dell'esecuzione vengono caricati nella stessa cartella mensile, ad esempio `homelab-backups/2026-12/mtrack_2026-12-18_14-57-49.dump`.

Per ogni database, in sequenza, il workflow:

1. crea un Kubernetes Job `pg-dump-*` nel namespace `n8n`;
2. attende il completamento tramite polling delle API Kubernetes, con timeout di un'ora;
3. verifica il dump con `pg_restore --list`;
4. legge il file da `/data/shared/backups/<execution-id>/`;
5. carica il file nella cartella mensile su Google Drive;
6. elimina dump e checksum locali solo dopo un upload riuscito;
7. produce un riepilogo finale, continuando con gli altri database anche in caso di errore.

Il Job usa l'immagine `postgres:15`, il formato custom compresso di `pg_dump`, il Secret `n8n-postgres-backup` e il PVC `n8n-shared-pvc`. Il Job viene eliminato automaticamente un'ora dopo il completamento; i file sul PVC non vengono eliminati dal TTL.

## Configurazione dopo l'import

1. Importa `workflow.json` in N8N.
2. Verifica che il nodo **Kubernetes token** possa leggere il token della ServiceAccount e che i nodi **Create Kubernetes Job** e **Get Kubernetes Job** lo utilizzino nell'header `Authorization`.
3. Nei nodi **Find Backup Month Folder**, **Create Backup Month Folder** e **Upload to Google Drive** seleziona, se richiesto dopo l'import, le credenziali Google Drive OAuth2.
4. Verifica la cartella padre nei nodi di ricerca e creazione. Nel workflow corrente è configurata `homelab-backups`; il nodo di upload riceve dinamicamente l'ID della cartella mensile `YYYY-MM`.
5. Verifica che nel cluster esista il Secret decifrato `n8n-postgres-backup` nel namespace `n8n`, con le chiavi `PGUSER` e `PGPASSWORD`.
6. Verifica che N8N sia configurato con `N8N_RESTRICT_FILE_ACCESS_TO=/data/shared;/home/node/.n8n-files` e che il Pod sia stato riavviato dopo la modifica. La precedente variabile `N8N_ALLOWED_FILESYSTEM_PATHS` non viene utilizzata dalla versione N8N corrente per questo controllo.
7. Esegui prima un test manuale con **Manual Test**, controlla il riepilogo finale e i file su Drive, quindi attiva il workflow.

Per modificare la lista dei database edita l'array `databases` nel nodo **Build Backup Items**. Per una prima prova con un solo database puoi temporaneamente lasciare un solo elemento nell'array.

## Gestione degli errori

- Un errore su un database viene registrato nel riepilogo e non blocca i backup successivi.
- Se l'upload su Drive fallisce, il dump locale viene conservato per consentire il recupero manuale.
- I Job restano disponibili per un'ora dopo la fine, per consentire l'accesso ai log.
- Il controllo `pg_restore --list` verifica la leggibilità dell'archivio, ma non sostituisce un ripristino completo di prova.
- Il nome del Job è deterministico (`pg-dump-<database>-<execution-id>`). Dopo la POST il workflow verifica sempre lo stato del Job tramite GET: anche se la risposta alla creazione va in timeout o non viene interpretata correttamente, un Job effettivamente creato viene comunque seguito fino al completamento.
- Se la GET restituisce `404`, il Job viene considerato effettivamente assente e il database viene registrato come fallito. Gli altri errori temporanei durante il polling vengono invece riprovati fino al timeout complessivo.
- Evita esecuzioni manuali e schedulate sovrapposte: ricerca e creazione della cartella mensile non sono atomiche e due esecuzioni concorrenti potrebbero creare cartelle `YYYY-MM` duplicate.

## Dump di grandi dimensioni

Se i dump crescono fino a occupare una parte significativa della RAM di N8N, valuta `N8N_BINARY_DATA_MODE=filesystem`: evita di mantenere l'intero file in memoria e consente a Google Drive di usare lo streaming resumable invece del multipart in memoria.

Il workflow utilizza HTTP Request `4.4`, Google Drive `3` e Read/Write Files from Disk `1.1`, in linea con l'installazione N8N corrente.

Le chiamate alle API Kubernetes usano `allowUnauthorizedCerts`, come nel setup HTTP interno attuale. In alternativa è possibile configurare la CA del cluster in N8N e disabilitare questa opzione.
