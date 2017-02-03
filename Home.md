# **Welcome to the Java-Sockets wiki!**

##Funzione
***
Questo software è sviluppato con l'obbiettivo di creare un programma che usando i socket consenta la comunicazione tra un client e un server.

##Specifiche
***
1. Software sviluppato in linguaggio Java;
2. Al primo accesso il server richiederà di inserire il nickname dell'utente per salvarlo in una lista;
3. Il server accetta più utenti diversi sullo stesso computer e ovviamente anche da altri pc;
4. Utilizzo di una lista per migliorare la gestione dello spazio di memoria per il salvataggio del nickname degli utenti;
5. Il server memorizza il client tramite: ip address, porta, porta locale
6. tramite il comando !exit l'utente può uscire;
7. tramite il comando !clientlist l'utente può visualizzare tutti gli utenti connessi al server;
8. tramite il comando !group e possibilie vedere i vari comandi della chat;
 * tramite il comando !newGroup si può creare un nuovo gruppo se il nome del gruppo non è presente in lista; 
 * tramite il comando !joinGroup ci si può unire al gruppo; 
 * tramite il comando !listGroup si possono vedere i nomi di tutti i gruppi disponibili;
 * tramite il comando !back e possibile tornare indietro;

Per salvare i nickname degli utenti connessi abbiamo utilizzato una lista creata nel ServerTestoMultithreaded, che permette poi successivamente di stampare i nomi dei client connessi tramite il comando !clientlist oppure di creare una chat di gruppo tramite il comando !group.

##Lista dei file utilizzati
***
###Server 
 
 * ServerTestoMultiThreaded.java ---> Classe main che crea il thread e contiene la lista degli utenti.
 * SocketWorker.java ---> Questo file contiene tutte le funzioni del programma descritte sopra.
 * ChatGroup ---> classe che contiene l'algoritmo per la gestione delle chat.

###Client 

 * ClientTesto.java ---> Verifica la correttezza dei parametri inseriti (indirizzo ip e numero di porta) e cerca di stabilire una connessione con il server. 

 * Listener.java ---> Cerca di connettersi al Socket e scrive il testo ricevuto dal server sul terminale.

##Licenza : Open Source
***
Per creare il programma abbiamo utilizzato del codice open source già esistente ;)