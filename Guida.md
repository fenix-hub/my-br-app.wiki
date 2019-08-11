La versione *Free*, disponibile al download in [questi link](https://github.com/fenix-hub/my-br-app/wiki/Introduzione#versione-free---versione-pro), offre le funzionalità base per una corretta e veloce gestione delle prenotazioni nel proprio locale.
In questa guida potrete trovare la descrizione dettagliata di tutte le funzioni *Free*, con uno sguardo rapido anche a quelle presenti nella versione *PRO*.

## Prima installazione
Se è la prima volta che aprite il programma dopo averlo scaricato, verrano richieste una serie di informazioni relative al locale che si sta gestendo e al proprio personale.  
Verranno segnati con un `*` rosso tutti i campi obbligatori per il corretto funzionamento del software.  
Ad ogni modo, sia i campi obbligatori che quelli opzionali potranno essere modificati in seguito da parte dell'Amministratore o dei membri dello staff addetti a tali modifiche.
**@immagine**

### Compilazione dei campi  
Le informazioni richieste si suddivideranno in *Informazioni sul Locale*, *Informazioni sul Proprietario*, *Informazioni sullo Staff*. Tutte queste informazioni rimangono private, in locale, e non accessibile in alcun modo se non dal proprietario stesso (attraverso il proprio account, una volta terminata l'installazione) o da chi per primo ha installato il software.
 
| Informazioni sul Locale | Informazioni sul Proprietario | Informazioni sullo Staff |
| :---:  | :---: | :---: |
| Nome del locale*  | Nome* | Numero di Membri* |
| Proprietario*  | Cognome* | Nome Utente* *(3.)* |
| Regione | Ruolo* *(1.)* | Password Utente |
| Città  | Nome Utente* *(2.)* | Livello del Personale* *(4.)* |
| Via | Password Utente* |  Ruolo* *(5.)* |
| Telefono | Conferma Password Utente* | |


### Specifice sui campi  
- *(1.)* per *Ruolo* si intende il livello dal punto di vista del software, e non il livello del personale dal punto di vista aziendale. Poichè è il campo nella sezione "Proprietario", automaticamente è impostato su **Amministratore Proprietario**.  
Per una guida più specifica ai **Ruoli** del software, visitare la [sezione Ruoli]();  
- *(2.)* i campi *Nome Utente* e *Password Utente* saranno i dati di accesso utilizzati per l'account aziendale nel software. Il nome utente può essere diverso dai dati personali del Proprietario.  
- *(3.)* tutti i campi relativi ad ogni membro dello staff saranno generati automaticamente in base al numero di membri dello staff che è stato inserito nel campo precedente. Il *Nome Utente* può essere il nome completo effettivo dell'utente *(es. Mario Rossi)* , e la *password* è un campo opzionale. Può essere lasciato vuoto così che chiunque abbia l'accesso a tale account, ma può essere inserita in futuro (solo da parte dei ruoli "Amministratore" e "Tecnico").  
- *(4.)* il *livello del personale* deve rispecchiare quello aziendale *(es. "Cameriere", "Capo Sala", "Somelier", "Cuoco", "Direttore", ecc...)*. **Il *Livello del Personale* non coincide con il *Ruolo***: due camerieri possono avere ruoli diversi, ovvero privilegi diversi nella gestione del software.
- *(5.)* il ruolo dal punto di vista della gestione del software.

Terminata la compilazione dei campi, il software sarà inizializzato e nel giro di pochi secondi sarà subito funzionante.


## Schermata Principale
Ogni volta che il software verrà aperto, comparirà la sezione di accesso all'interno della schermata principale.
Immediata e pulita, chiederà di inserire solamente il *Nome Utente* e la *Password* (se necessaria) per l'accesso al proprio account.  
L'utilizzo di un account è necessario nel momento in cui si vuole garantire ad ogni membro del proprio personale di poter gestire autonomamente, ma in sincronia con gli altri utenti, le prenotazioni e i tavoli.  
Inoltre, l'utilizzo di un account permette agli *Amministratori* e all'*Amministratore proprietario* di poter monitorare l'attività di ogni utente attraverso il [pannello delle attività]() nella sezione **[Staff]()**.
![Accesso](https://github.com/fenix-hub/my-br-app/blob/source-code/SCREENSHOTS/accesso.png)
  

## Interfaccia Generale

### Barra superiore
La *barra superiore* contiene informazioni relative al software, i bottoni per gestire la finestra, e in qualsiasi punto della barra superiore è possibile trascinare la finestra del software.  
In alto a sinistra avremo il nome dell'applicazione (*MyBookingRestaurant*) accompagnato dal nome del ristorante, il codice della sua versione (codice numerico + letter che identifica il tipo, **"F"** free - **"P"** pro).  
In alto a destra il bottone per minimizzare la finestra (-) e chiudere l'applicazione (x).  

### Menu
Sulla sinistra sarà sempre disponibile un *Menu* (fisso nella versione *free) che permetterà di interagire con le varie parti del Software, suddiviso in *"Sezioni"*.
Le sezioni attualmente presenti nel software sono:
- [Prenotazioni]()
- [Tavoli]()
- [Clienti]()
- [Materiali]()
- [Statistiche]()
- [Staff]()
- [Pannello]()
- [Impostazioni]()  
La versione **Free** presenterà le voci accessibili: Prenotazioni, Tavoli, Staff, Pannello, Impostazioni. 
Alcune delle funzionalità presenti in queste voci saranno accessibili solo nella versione **PRO**. 
Le restanti voci, tutte oscurate, saranno invece disponibili per la versione **PRO**, ovvero: Clienti, Materiali, Statistiche, (altre).
> La versione PRO permette di ottenere l'accesso COMPLETO al software, con l'aggiunta di funzinalità personalizzate se richieste.  

### Sottomenu
Nella parte bassa di ogni Sezione sarà sempre presente un sottomenu. Questo sottomenu permette di accedere alle varie funzionalità della sezione in cui si sta navigando.  
Le varie voci del Sottomenu, per ogni Sezione, sono:  

| Prenotazioni | Tavoli | Clienti | Materiali | Statistiche | Staff | Pannello | Impostazioni |
| :---:  | :---: | :---: | :---:  | :---: | :---: | :---:  | :---: |
| Nuova Prenotazione | | | | | | | |
| Elimina Prenotazione | | | | | | | |
| Modifica Prenotazione | | | | | | | |
| Elenco Prenotazioni | | | | | | | |

## Sezioni
### Pannello
Una volta effettuato l'accesso, un *Pannello* darà le informazioni principali relative all'utente connesso (nome e ruolo nello staff), e al ristorante (nome, telefono, via...) così che queste siano sempre disponibili a chiunque per qualsiasi evenienza.  
Non è possibile modificare queste informazioni:
solo un Amministratore può modificare i dati relativi ad un utente e al proprio ristorante.  
![Pannello](https://github.com/fenix-hub/my-br-app/blob/source-code/SCREENSHOTS/pannello.png)

### Prenotazioni (Elenco, Registra, Elimina, Modifica)
Nella sezione della *Gestione Prenotazioni* è possibile registrare una prenotazione compilando i campi (suddivisi in obbligatori ed aggiuntivi).   
E' sempre possibile visionare l'elenco completo delle prenotazioni, modificare una prenotazione e cancellare una prenotazione.  
> La versione **PRO** implementa il sistema automatizzato di registrazione di un cliente: ogni volta che viene registrata una prenotazione, il software verifica nel proprio database che questo clienta esista. Se esiste ne viene registrata una nuova prenotazione, altrimenti il cliente entra automaticamente nell'elenco dei clienti del locale.  

![Prenotazioni](https://github.com/fenix-hub/my-br-app/blob/source-code/SCREENSHOTS/prenotazioni.png)

### Clienti [PRO] (Elenco, Registra, Prenota, Gestisci)
> Questa sezione è esclusiva alla versione PRO

Nella sezione della *Gestione Clienti* è possibile registrare un nuovo cliente compilando i campi (suddivisi in oblbigatori ed aggiuntivi).  
Attraverso il bottone *elenco* è possibile visualizzare l'elenco completo di tutti i clienti per cui è stata registrata una prenotazione. Da qui è possibile effettuarne una nuova prenotazione con i campi già compilati. Automaticamente, il sistema incrementerà il numero di prenotazioni effettuate, e terrà sempre collegato il cliente con ogni singola prenotazione registrata.  
Con il bottone *gestione* è possibile modificare o eliminare uno o più clienti nel proprio elenco.  
Con il bottone *registra* è possibile registrare un nuovo cliente.  
![Clienti](https://github.com/fenix-hub/my-br-app/blob/source-code/SCREENSHOTS/clienti.png)
