## Informazioni generali
### Team members

Federico Giarrè, 209084, github: Jiarre  


Emanuele Civini, 209304, github: ciwines  


Thomas Trevisan, 209518, github: Thomas2710

### Project idea

Applicazione per gestire simultaneamente diverse prenotazioni, organizzate in un tour


Github repository(front-end): https://github.com/Thomas2710/Scroccotour_frontend.git


Apiary.io: https://scroccotourbakcend.docs.apiary.io/# 

Deployment Heroku backend: https://scroccotour-backend.herokuapp.com/

Deployment Heroku frontend: https://scroccotour-frontend.herokuapp.com/

## Struttura del progetto 
Entrambe le repository contengono i file di node per avviare correttamente il programma, e una cartella src all’interno della quale sono presenti i file del programma stesso. 
Per la repository di front-end, la cartella src contiene il router generale index.js, e una cartella public contenente le pagine html e gli script javascript da servire.
Per quanto riguarda la repository di back-end, all’interno della cartella src oltre al router index.js, sono presenti due ulteriori cartelle models e routes,la prima utilizzata per contenere i file che definiscono i modelli di documento di MongoDB, la seconda usata per i file che si occupano di servire  le API REST, divise tra i file per funzionalità.

Come strategia di branching, nel back-end, abbiamo deciso di creare un branch per ogni divisione logica dell’applicazione. Di conseguenza, abbiamo raggruppato le user story per funzionalità, ad esempio tutte le user stories che coinvolgono l’autorizzazione e l’autenticazione all’applicazione sono state implementate in un unico branch auth. 
Per quanto riguarda la repository di front-end, abbiamo deciso di tenere solo il branch main in quanto le pagine da servire non sarebbero state modificate da tanti membri diversi. Inoltre adottare una strategia “un branch per user story” avrebbe generato tanti branch la cui funzione era modificare un singolo file HTML. In questo modo abbiamo potuto avere uno sviluppo più semplice e lineare che ci ha permesso di concentrarci maggiormente sul backend. Nel secondo sprint abbiamo deciso di adottare una strategia di branching simile al backend in quanto è prevista l’interazione di più sviluppatori sullo stesso file. 

### Product backlog
https://docs.google.com/document/d/1gxDxE8sbq9EViZHV6aHkZDVM46iSRAoTxiemD33eE5Q/edit?usp=sharing

### Definizione di “Done”
La definizione di done adottata dal nostro team comprende che il codice di un task rispetti i seguenti criteri:
* è stato commentato
* ha superato il testing
* peer reviewed da almeno due membri del gruppo
* approvato dal product owner
* inviato nel suo ramo specifico di github
* viene fatto il merge con il main

## Sprint #1

### Goal
Il goal dello sprint è di avere un applicazione che rispecchi le funzionalità essenziali di scrocctour: autenticazione, pubblicazione alloggio e creazione tour.
Attraverso la nostra scelta alla fine dello sprint avremo una versione di Scroccotour dove gli utenti potranno registrarsi, effettuare l’accesso, caricare uno dei propri alloggi da rendere disponibili, creare un tour, sia manualmente che attraverso la funzione random tour, e scegliere gli alloggi per ogni meta scelta del tour. Gli utenti potranno anche visualizzare la lista dei propri alloggi caricati sulla piattaforma.


### Sprint planning
[sprint backlog](https://docs.google.com/spreadsheets/d/1pUMC-l5k7toYtjG52I4lgcDVXaf8va_WOqh5D3mSuxU/edit?usp=sharing)


Durante lo sprint planning, sono state decise le user story da implementare per la realizzazione dello sprint goal. 
Durante la discussione, sono emerse ulteriori user stories necessarie per sviluppare l'applicazione, come la visualizzazione del profilo e la visualizzazione delle mete di cui si è host. Di conseguenza, dopo aver ottenuto l'approvazione del product owner, sono state aggiunte al product backlog.


Per soddisfare lo sprint goal, abbiamo notato che le user stories si ramificavano in tre categorie principali:
1. **Autenticazione**: comprende le user stories di registrazione, login e logout
2. **Sviluppo pagina del profilo**: comprende le user stories di visualizzazione profilo, pubblicazione alloggio e lista mete in cui si è host
3. **Creazione tour**: comprende le user stories di creazione tour, ricerca delle mete, scelta dell'alloggio per una meta, prenotazione tour e tour consigliato

Nonostante non si adatti perfettamente all'obiettivo del goal, la user story "tour consigliato" è stata inserita per arrivare alla quota di team velocity decisa. Abbiamo scelto questa user story invece di altre con gli stessi story points in quanto è inerente al resto delle user stories scelte per lo sprint(in particolare a quelle riguardanti la creazione del tour), riducendone così lo sforzo implementativo.
Le varie user stories sono poi state divise in task. Abbiamo deciso di adottare un formato unificato per le varie user stories, ove possibile.
In questo meeting abbiamo preso varie decisioni, tra cui l'implementazione della UI in bootstrap,e la gestione del front-end attraverso un server node diverso da quello di back-end. Questo comporta poi due diverse istanze di heroku per fare deploy dell'applicazione intera.

        

### Test cases
Nel seguente spreadsheet sono presenti tutti i test cases effettuati per verificare il funzionamento previsto dal backend: [test cases](https://docs.google.com/spreadsheets/d/13qqJC-oTpCPlzXFDo7bAp2kF0t6_qYxO3q6EH6gcWQs/edit?usp=sharing)

### Sprint review
Durante la review dello sprint sono venute alla luce alcune difficoltà incontrate. 
Alcuni task non sono stati portati a termine, in particolare l'implementazione di un sistema di notifiche che informi gli host di prenotazioni avvenute. Inoltre l'idea di implementare le mappe da google maps è stata accantonata durante questo meeting. La pagina di creazione tour non si comporta come desiderato, lasciando problemi nella prenotazione relativi alle date delle varie tappe.
Nel visionare la demo, è venuta fuori come questione anche quella di aggiungere più bootstrap nella UI, ancora troppo minimalista.
Oltre a questi punti, abbiamo ritenuto soddisfacente il quantitativo di story points risolti, molto prossimo a quello stabilito.

### Product backlog refinement
Le uniche modifiche effettuate, ovvero l'aggiunta di alcune user stories descritte in precedenza, sono state decise durante il meeting di sprint planning. Al di fuori di questo non sono stati effettuati cambiamenti e per questo, da quel momento, il product backlog non ha subito cambiamenti. Riteniamo inoltre che le attuali user stories previste siano complete e permettano di sviluppare per intero Scroccotour per come è stato concepito fino alla prima release.

### Sprint retrospective
Durante il meeting conclusivo dello sprint il team ha discusso punti di forza e criticità mostratisi durante questi 14 giorni. In particolare, siamo giunti alla conclusione che abbiamo avuto una buona precisione per quanto riguarda la stima dell’effort necessaria per svolgere ogni task. Possiamo dire questo perché siamo riusciti a completare la quasi totalità dei task previsti nei tempi previsti.
Dall'altra parte, le principali difficoltà hanno riguardato il design delle API, in cui a volte(specialmente dove front-end e back-end di una story venivano svolti da persone diverse) i dati forniti e i dati richiesti differivano. Questi disguidi sono stati risolti tutti nei meeting giornalieri,tuttavia solo una volta che si era perso del tempo per risolvere questi problemi. Per il prossimo sprint, abbiamo deciso di concordare in anticipo gli elementi tornati tramite API. Nel prossimo sprint, è stato deciso di implementare la pagina di creazione tour in modo che forzi la scelta dell'alloggio per ogni meta, per risolvere un problema discusso nello sprint review.



## Sprint #2

### Goal
Come goal di questo sprint è stato deciso di completare le user stories mancanti dal product backlog del release plan. Essendo a fine sprint programmata una release, l'applicazione deve avere tutte le funzionalità decise a inizio release plan.


### Sprint planning
[sprint backlog](https://docs.google.com/spreadsheets/d/1pUMC-l5k7toYtjG52I4lgcDVXaf8va_WOqh5D3mSuxU/edit?usp=sharing)

Come da goal, le user stories che abbiamo deciso di implementare sono tutte le user stories rimanenti nel product backlog. Quest'ultimo era infatti pensato per essere la giusta mole di lavoro per una release. Di conseguenza, le user stories che abbiamo deciso di implementare sono:
1. Modifica Tour
2. Copia Tour
3. Ricerca Tour
4. Recensione dei guest
5. Recensione degli host
6. Lista Tour
7. Dettaglio Tour
8. Aggiungi Tour ai preferiti
9. Salva un Tour in creazione come bozza
10. Lista prenotazioni ricevute

A queste si aggiunge il task delle notifiche che non siamo riusciti a completare durante il primo sprint. Le notifiche sono state pensate per essere delle email. 
Essendoci trovati a nostro agio con il formato dei task usato nel primo sprint, anche in questo sprint il pattern di divisione delle user stories in task è rimasto lo stesso.
Discutendo dell'applicazione da avere per la release, abbiamo pensato non fosse accettabile avere una release in cui gli host non potessero rifiutare le prenotazioni degli utenti. Questa mancanza rende anche superfluo l'uso delle recensioni per i guest, il cui scopo è appunto dare la possibilità ad un host di valutare se accettare o meno un guest nella propria casa.
Dunque, è stato aggiunta la user story "Rifiutare una richiesta di prenotazione". 

        

### Test cases
[test cases](https://docs.google.com/spreadsheets/d/13qqJC-oTpCPlzXFDo7bAp2kF0t6_qYxO3q6EH6gcWQs/edit?usp=sharing)

### Sprint review
Nella fase iniziale dello sprint, ci siamo imbattuti in qualche problema nell'implementazione delle notifiche via email. In particolare, il metodo che intendevamo usare è stato deprecato da Google appena una settimana fa. Altri metodi più complessi sono stati accantonati per questo sprint, già molto gravoso come carico di lavoro. Su questo punto infatti, non siamo riusciti a completare tutte le user stories, lasciando incompleta la possibilità di rifiutare una prenotazione. Ad eccezione di queste due cose, ci riteniamo molto soddisfatti del lavoro svolto nel poco tempo a disposizione.
Ci sono inoltre stati alcuni problemi con i testing automatici tramite jest. Nel caso di API che andavano a modificare il database, non abbiamo creato delle funzioni per automatizzarne il testing in quanto non si potevano ripetere due volte, considerando che l'inserimento andava a modificare lo stato del database.

### Product backlog refinement
Avendo implementato tutte le funzionalità principali dell'applicazione, per i prossimi step abbiamo pensato si potessero rendere più utilizzabili alcune funzionalità. Ad esempio, è possibile migliorare la creazione Tour permettendo maggiore flessibilità nella scelta degli alloggi per le mete, senza forzare la scelta ad ogni passo. Anche l'aggiunta di una mappa che calcoli il percorso tra le varie destinazioni è fortemente suggerita al fine di rendere la user experience migliore possibile. Anche le pagine che visualizzano tour, come "TopTour" e "I miei Tour", possono essere migliorate ponendo dei filtri di ricerca per i tour che si vuole visualizzare.
Per il prossimo sprint, da valutare ovviamente nello sprint planning, ci potrebbe anche essere la possibilità di migliorare la UI implementandola con dei framework come React.js o Vue.js. A questo proposito, avere già impostato il front-end in un server node aiuta sicuramente a diminuire il carico di lavoro.

### Sprint retrospective
Essendo l'ultimo sprint prima della release, il carico di lavoro è stato molto importante. Il fatto di aver stimato male inizialmente alcuni task ci ha fatto arrivare a questo sprint con molti più story points dello scorso, non permettendo quindi il completamento di tutti i task. Nonostante alcuni di essi si siano rivelati più ardui del previsto, l'applicazione che siamo arrivati a sviluppare è comunque più che funzionante e disponibile ad una prima release. Come spiegato nel product backlog refinement, è ancora molto grezza e molte cose sono ancora da perfezionare, tuttavia siamo soddisfatti del lavoro fatto e del risultato ottenuto. Come paragone al precedente sprint, riteniamo che la comunicazione sia di gran lunga migliorata, soprattutto nelle riunioni molto più chiare e concise che portavano dritto al cuore dei problemi. Grazie a questo, gli sprechi di tempo sono stati di gran lunga ridotti. Per i prossimi sprint, rimane ancora da aggiustare il tiro per quanto riguarda la team capacity.

## Sezione finale

### Diagramma infrastrutturale, CI/CD e stack tecnologico utilizzato
![Alt text](https://github.com/thomas2710/Scroccotour/blob/main/IS2.png?raw=true "Diagramme infrastrutturale")
Come stack tecnologico abbiamo utilizzato: per il backend Javascript, Node.js, Express.js, Mongoose, CORS e jsonwebtoken; per il database abbiamo utilizzato MongoDB, hostato attraverso MongoDB Atlas; per il frontend Javascript, HTML5, Bootstrap v5 e jQuery.
Per quanto riguarda CI / CD abbiamo deciso di integrare il deployment automatico del backend tramite Github Actions, le quali, tramite il file di configurazione che abbiamo scritto, vanno ad effettuare i test e, in caso di successo, effettuano il deploy del backend su Heroku. Qualora i test dovessero fallire, rimarrà attiva la versione precedente. 

### Conclusioni

Durante questi due sprint il team di sviluppo è riuscito a implementare e fare deploy di una release stabile del progetto ScroccoTour. Nonostante ci siano stati parecchi problemi sia a livello tecnico che di design nel corso dei due sprint, questi ultimi sono stati risolti grazie alla comunicazione e alla collaborazione all'interno del team. Ogni membro infatti ha saputo dare un aiuto ai collaboratori, sia a livello più tecnico che anche solo nel dare un punto di vista aggiuntivo per affrontare un problema riscontrato. Alla fine dei due sprint la release rilasciata è comparabile quasi completamente alla versione inizialmente immaginata del progetto, quindi siamo molto contenti della gestione del lavoro e delle tempistiche. Riguardo alle tempistiche, troviamo che la nostra stima sia stata abbastanza corretta. In conclusione, il team è generalmente molto contento del lavoro svolto in questi due sprint e userà le conoscenze acquisite (sia in termini di competenze tecniche che come metodologie agile) per portare avanti il lavoro nei prossimi sprint.