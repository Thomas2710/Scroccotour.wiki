## Informazioni generali
### Team members

Federico Giarrè, 209084, github: Jiarre  


Emanuele Civini, 209304, github: ciwines  


Thomas Trevisan, 209518, github: Thomas2710

### Project idea

Applicazione per gestire simultaneamente diverse prenotazioni, organizzate in un tour


Github repository(front-end): https://github.com/Thomas2710/Scroccotour_frontend.git


Apiary.io: https://scroccotourbakcend.docs.apiary.io/# 



## Struttura del progetto 
Entrambe le repository contengono i file di node per avviare correttamente il programma, e una cartella src all’interno della quale sono presenti i file del programma stesso. 
Per la repository di front-end, la cartella src contiene il router generale index.js, e una cartella public contenente le pagine html e gli script javascript da servire.
Per quanto riguarda la repository di back-end, all’interno della cartella src oltre al router index.js, sono presenti due ulteriori cartelle models e routes,la prima utilizzata per contenere i file che definiscono i modelli di documento di MongoDB, la seconda usata per i file che si occupano di servire  le API REST, divise tra i file per funzionalità.

Come strategia di branching, nel back-end, abbiamo deciso di creare un branch per ogni divisione logica dell’applicazione. Di conseguenza, abbiamo raggruppato le user story per funzionalità, ad esempio tutte le user stories che coinvolgono l’autorizzazione e l’autenticazione all’applicazione sono state implementate in un unico branch auth. 
Per quanto riguarda la repository di front-end, abbiamo deciso di tenere solo il branch main in quanto le pagine da servire non sarebbero state modificate da tanti utenti diversi. Inoltre adottare una strategia “un branch per user story” avrebbe generato tanti branch la cui funzione era modificare un singolo file HTML. In questo modo abbiamo potuto avere uno sviluppo più semplice e lineare che ci ha permesso di concentrarci maggiormente sul backend. Nel secondo sprint abbiamo deciso di adottare una strategia di branching simile al backend in quanto è prevista l’interazione di più sviluppatori sullo stesso file. 

### Product backlog
https://docs.google.com/document/d/1nszHSoBXbSu4M1YmBur4U6yMPGcNlj2VhXSz8A38gc8/edit?usp=sharing

### Definizione di “Done”
Il team ha deciso di considerare una user story come Done quando le sue funzionalità sono completamente funzionanti, sono state testate e sono state integrate all’interno del relativo scopo. Ad esempio, la user story legata alla registrazione di un nuovo utente è stata considerata "Done" quando è stata caricata la versione funzionante del backend e del frontend  di questa feature sui rispettivi branch.

## Sprint #1

### Goal

### Sprint planning


### Test cases
Nel seguente spreadsheet sono presenti tutti i test cases effettuati per verificare il funzionamento previsto dal backend: [test cases](https://docs.google.com/spreadsheets/d/13qqJC-oTpCPlzXFDo7bAp2kF0t6_qYxO3q6EH6gcWQs/edit?usp=sharing)

### Sprint review

### Sprint backlog
https://docs.google.com/spreadsheets/d/1pUMC-l5k7toYtjG52I4lgcDVXaf8va_WOqh5D3mSuxU/edit?usp=sharing

### Sprint retrospective
