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

# Strutture ad accesso calcolato

## Indici

Un *indice* mappa delle chiavi di ricerca all'indirizzo del file cercato.

Ci sono due tipi di indici principali:
- ISAM (*Indexed sequential access method*)
- Ad albero
    Principalmente B-tree

Diversi tipi di indici sono categorizzati in *clustered/unclustered* e *densi/sparsi* in base alle loro proprietà.

### (Un)clustered

> Un indice è detto *clustered* se l'organizzazione e l'ordinamento delle entrate dell'indice corrisponde all'ordinamento dei file a cui le entrate corrispondono.

Questi indici sono utili per operare su range di valori o per accessi ad elementi con chiavi vicine, ma necessitano di mantenere l'ordinamento quando i dati sono modificati

![Indici clustered v.s. unclustered](./images/indici-clustered-unclustered.png)

### Densi/sparsi

> Un indice è *denso* se possiede un puntatore per ogni valore della chiave nel file.

> Un indice è *sparso* se esiste un puntatore per ogni **pagina** del file riferito.

> [!NOTE]
> Un indice sparso deve essere clustered

### Indici ISAM

Consideriamo un file di $N$ record con campo chiave $K$ ordinato secondo $K$.

Gli indici ISAM sono file le cui pagine contengono record `(K, Pagina)`, dove $K$ è il primo valore del campo chiave contenuto nella pagina puntata dal campo `Pagina` secondo l'ordinamento su $K$.

Usando questi indici possiamo effettuare ricerche veloci con la ricerca binaria, senza dover effettuare la ricerca sull'intero file record.

### Indici ad albero

Possiamo estendere l'idea degli indici ISAM creando *indici per gli indici*, e poi indici per gli indici degli indici... fino a che non arriviamo ad un indice con 1 solo blocco.

In questo modo otteniamo una struttura ad albero, in particolare un B-tree.

Ogni nodo dell'albero è rappresentato da un blocco contenente $n$ chiavi e $n+1$ puntatori ad altri blocchi dell'indice, tranne all'ultimo livello dove punteranno al file principale. Le chiavi dentro i nodi rispettano le proprietà di ordinamento dei B-tree.

![Indice B-tree](./images/indice-btree.png)

Usando questo tipo di indice, il numero di accessi sarà lo stesso per qualsiasi dato, ed è pari al numero di livelli dell'albero (+1 perché l'altezza dell'albero non considera il file principale) ($=\log_F(N)$).

> [!NOTE]
> Blocchi pieni causano riordinamenti quando viene inserito un dato, quindi spesso vengono lasciati spazi liberi nei blocchi. Però per i B-tree blocchi più pieni porta ad alberi più bassi, quindi in genere si impone che i blocchi indice siano pieni almeno a metà
