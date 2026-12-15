I DBMS sono formati da 2 parti principali: la parte logica che gestisce i comandi SQL, e una parte che si occupa di gestire i dati in memoria secondaria.

![Schema DBMS](./images/schema-dbms.png)

Dato che l'accesso a memoria secondaria è lento, i DBMS cercano di organizzare i dati in modo da minimizzare gli accessi a disco.

Per misurare il costo delle operazioni, usiamo il numero di accessi in memoria secondaria (dato che il tempo effettivo dipende dalla macchina). Un accesso è definito come un trasferimento di un blocco da memoria secondaria a memoria centrale o viceversa.

# Relazioni

Ogni relazione corrisponde ad un file contenente *record* con numero e tipo dei campi corrispondente alle colonne della tabella.

Oltre ai campi che corrispondono alle colonne, i record possono contenere *metadati* sul record stesso o *puntatori* ad altri record o blocchi.

I metadati possono includere il tipo del record, la lunghezza del record, o un bit che indica se il record è in uso o "cancellato".

# Blocchi

Oltre a contenere record, i blocchi possono essere utilizzati per contenere puntatori ad altri blocchi o metadati utilizzati per navigare meglio la base di dati.

Se un blocco contiene solo record di lunghezza fissa, sarà suddiviso in aree di lunghezza fissa corrispondenti ai record. I bit che indicano quali "sottoblocchi" sono utilizzati sono raccolti al'inizoi del blocco.

I blocchi che contengono solo puntatori sono detti *directory*, e anch'essi hanno dimensione fissa. Contengono una lista di puntatori terminata con un byte nullo.

# Organizzare i dati

Alcuni modi di organizzare i dati sono:
- Seriale
    Ordine di inserimento
- Accesso calcolato
    Presenti file accessori (indice)
- Sequenziale
    I dati seguono un ordinamento specifico
- Per chiave
- Per attributi non chiave

Una certa organizzazione è caratterizzata da:
- Spazio occupato in memoria
- Costo delle operazioni

> [!NOTE]
> Useremo il termine **chiave** *non* nel senso di teoria relazionale, ma nel senso di "chiave di ricerca".

## Scegliere un'organizzazione

Un DBMS deve essere efficiente. Ma diverse basi di dati hanno necessità diverse. È quindi importante scegliere l'organizzazione fisica che soddisfa al meglio la necessità della base di dati specifica.

Per esempio, una base che non prevede aggiornamenti o cancellazioni deve essere molto veloce solo nell'inserimento.

---

Vediamo ora alcune possibili organizzazioni.

# Organizzazione seriale (o heap file)

I dati sono memorizzati uno dopo l'altro, in ordine di inserimento.

Questa organizzazione è semplice, ma poco efficiente. Può andare bene per basi di dati di piccole dimensioni.

# Organizzazione sequenziale

I dati sono ordinati sul valore degli attributi, tipicamente le chiavi.

Questa organizzazione presenta ricerche molto veloci (binary search), ma gli inserimenti necessitano il riordinamento dei dati.
