# Progetto TicTacToe

I concetti imparati dallo sviluppo del programma sono i seguenti:

 - Cosa e' un Thread
 - Creazione e dichiarazione di un Thread
 - Uso di thread.start()
 - Uso di thread.join()
 - Uso di thread.interrupt()
 - Interrompere temporaneamente thread usando TimeUnit.MILLISECONDS.sleep();
 - Generazione numeri random
 - Concetto di variabile statica
 - Utilizzo della notazione @Override
 
# Cosa e' un Thread

Un **Thread** è una suddivisione di un programma in uno o più sottoparti in modo da poter essere seguite in modo concorrente 
Un sistema in grado di eseguire Thread viene chiamato **sistema multi-threading**.

Sono molto utili quando c'è la necessità di dover eseguire **più operazioni contemporaneamente**
come ad esempio quando c'e' la necessita' gestire l'interfaccia grafica di un programma mentre si esegue una ricerca di un valore dato in input.

Infatti se non si utilizzassero i thread il thread principale, che prima si occupava della finestra del programma, effettuerebbe la ricerca dell'input non rispondendo ad esempio al clic su un bottone dell'interfaccia in quanto gia' occupato.

Quindi per ovviare al problema lo si scompone dando ad un thread la gestione dell'interfaccia e ad un altro l'incarico di effettuare la ricerca.

Un po' come in un ristorante: con un solo cameriere (che in questo caso rappresenta solo il programma senza thread), molti clienti resterebbero molto tempo ad aspettare quindi si da a più camerieri il compito di servire clienti diversi velocizzando il tempo richiesto per accontentarli tutti (mentre in questo ultimo esempio i camerieri rappresenterebbero un programma con più thread).


# Creazione e dichiarazione di un Thread

In java abbiamo appreso che per dichiarare un thread e quindi crearlo bisogna scrivere il seguente codice:

            Thread NomeThread = new Thread(new ClasseCheImplementaRunnable(EventualiParametri));

Dove **"ClasseCheImplementaRunnable"** e' una classe personalizzata che implementa **Runnable**

Come ad esempio:

          class ProvaPerGitHub implements Runnable{
          }

Gli **"EventualiParametri"** ovviamente dipende dal costruttore della classe che implementa **Runnable**

In caso si costruisse una classe con questo tipo di costruttore:

          class ProvaPerGitHub implements Runnable{
               
              public ProvaPerGitHub(String Messaggio)
              {
              }

          }

In questo caso la dichiarazione del thread dovra' contenere anche i parametri da passare al costruttore della classe che implementa **Runnable**

Usando questo esempio la dichiarazione di un thread con questa classe sarebbe: 

                  Thread NomeThread = new Thread(new ProvaPerGitHub("Ciao"));

# Uso di thread.start()

Una volta dichiarati i **Thread**, prima di poter vedere veramente una suddivisione del lavoro, bisogna **farli partire**.

Per farlo, in Java, si utilizza il comando **Thread.start()**.

Esempio usando il thread di prima:

      NomeThread.start() //faccio partire il rispettivo thread

Questa procedura', pero', non fa altro che invocare il metodo **run()** all'interno della classe passata come parametro alla creazione del Thread, che deve per forza contenere un metodo con lo stesso nome all'interno della classe.

Infatti nell'esempio bisogna aggiungerlo:

         class ProvaPerGitHub implements Runnable{
               
              public ProvaPerGitHub(String Messaggio)
              {
              }

              @Override //verra' spiegato dopo
              public run()
              {
               //codice da far eseguire all'avvio del Thread
              }


          }

 Per fare in modo che all'invocazione di start() il thread faccia qualcosa basta inserire il codice all'interno di **run()**.

Dal momento dell'avvio il thread sara' completamente indipendente dal thread principale (il programma all'avvio) e **smettera' di esistere** o **quando avra' finito cio'** che deve fare o in casi particolari di **interruzione voluta**.

# Uso di thread.join()

Dal momento dall'avvio di un thread, il thread principale ovvero il programma continua la sua esecuzione.
Quindi se dopo la chiamata allo start() dei vari thread c'e' del codice verra' eseguito.

Ma se volessimo aspettare che un particolare thread o magari tutti i thread finiscano prima di continuare con l'esecuzione del thread principale o di un thread in generale?

Ecco che ci viene in aiuto **thread.join()**

Questo metodo permette, infatti, di aspettare che un thread finisca per andare avanti con l'elaborazione del thread da cui invocato.

Esempio senza join():

         public class ProvaPerGitHubMain
         {
           public static void Main(String[] args)
           {
                Thread Prova1 = new Thread(new ProvaPerGitHub("StringaInutile"));
                Prova1.start(); //esegue il thread 
                 
                //non attende che il thread finisce                

                System.out.println("Fine di tutti i thread") //viene eseguito subito

           }  
         }
 
        class ProvaPerGitHub implements Runnable{
               
              public ProvaPerGitHub(String Messaggio)
              {
                  
              }

              @Override //verra' spiegato dopo
              public run()
              {
               System.out.println("Esecuzione Thread!"); //codice di prova
              }


          }

Esempio con join():

         public class ProvaPerGitHubMain
         {
           public static void Main(String[] args)
           {
                Thread Prova1 = new Thread(new ProvaPerGitHub("StringaInutile"));
                Prova1.start(); //esegue il thread 
                 
                Prova1.join(); //ferma l'esecuzione del programma e continua quando Prova1 ha finito o viene interrotto           

                System.out.println("Fine di tutti i thread") //viene eseguito subito

           }  
         }
 
        class ProvaPerGitHub implements Runnable{
               
              public ProvaPerGitHub(String Messaggio)
              {
                  
              }

              @Override //verra' spiegato dopo
              public run()
              {
               System.out.println("Esecuzione Thread!"); //codice di prova
              }


          }

Ultima cosa ma non meno importante riguarda il try-catch con cui e' necessario circondare thread.join()

Esempio:

        public class ProvaPerGitHubMain
         {
           public static void Main(String[] args)
           {
                Thread Prova1 = new Thread(new ProvaPerGitHub("StringaInutile"));
                Prova1.start(); //esegue il thread 
                 
                try
                {
                Prova1.join(); //ferma l'esecuzione del programma e continua quando Prova1 ha finito o viene interrotto    
                }
                catch (InterruptedException ex) {
              System.out.println("Thread Interrotto!"); //se il thread da cui si e' invocata la proc join viene interrotto 
            viene scritto
             }       

                System.out.println("Fine di tutti i thread") //viene eseguito subito

           }  
         }
 
        class ProvaPerGitHub implements Runnable{
               
              public ProvaPerGitHub(String Messaggio)
              {
                  
              }

              @Override //verra' spiegato dopo
              public run()
              {
               System.out.println("Esecuzione Thread!"); //codice di prova
              }


          }

L'eccezione InterruptedException viene invocata quando il thread da cui viene invocato join() viene interrotto.

# Uso di thread.interrupt()

**thread.interrupt()**, invece, e' totalmente l'opposto di **join()**.

Infatti,**se e' possibile** cerca di fermare prematuramente il thread da cui viene invocato.

In verita' non interrompe immediatamente il thread in quanto farlo non e' sicuro e porterebbe piu' svantaggi che vantaggi

Bensi' attiva un flag (una variabile booleana) all'interno del thread in modo da far capire che il thread dovrebbe essere interrotto.
Quindi solo in casi possibili all'attivazione del flag il thread viene realmente interrotto. per fare in modo che l'interruzione sia possibile bisogna scrivere del codice in modo da controllare il flag e indirizzare il thread in una corretta interruzione.

Esempi di codice per interrompere un thread:

- Metodi bloccanti:

       //in questo caso, se invoco Prova1.interrupt()
          try {
           
            Prova1.sleep((long) 10000); // metodo bloccante che lancia un eccezione se viene richiesta l'interruzione
            
           
         } catch (InterruptedException e) { //viene catturata l'eccezione
             System.out.println("Thread Terminato");
             return //il thread ritorna cioe' si interrompe
         }        
   
 - Controllo nel run():

          @Override
               public void run() { //nel run() della classe del thread
                     while (!Thread.currentThread().isInterrupted()) { 
                     //si esegue un controllo per cui si esegue il codice solo se il flag di interrupted() non e' attivo
                                                                     
                     }//se il codice viene eseguito solo quando non e' interrotto, se lo diventa esce dal ciclo
              }//uscito dal ciclo, se non e' presente ulteriore codice uscira' dal run e si chiudera' il thread
    
     
# Interrompere temporaneamente un thread usando TimeUnit.MILLISECONDS.sleep();

**TimeUnit.MILLISECONDS.sleep()** permette di fermare temporaneamente il thread da cui e' stato invocato.

Come parametro richiede il numero, in questo caso, di millisecondi

Esempio:

           TimeUnit.MILLISECONDS.sleep(300) //ferma il thread corrente per 300 millisecondi

E' simile a **thread.sleep()** trattato precedentemente e come quest'ultimo deve essere circondato da try-catch

Esempio try-catch:

            try {
                TimeUnit.MILLISECONDS.sleep(300); //aspetta tempo casuale
            } catch (InterruptedException e) {
                //inserire codice da eseguire in caso di interruzione
               
            }

Quindi anche in questo caso se nel thread che sta "dormendo" viene attivato il flag del thread.interrupt() verra' catturata l'eccezione in modo da poter eseguire del codice per gestire la richiesta di interruzione

**Curiosita':** TimeUnit e' una classe che contiene altre unita' di misura come SECONDS o MINUTES quindi se voglio aspettare un secondo posso scrivere: TimeUnit.MINUTES.sleep(nminuti)

### NB: per usare TimeUnit bisogna importare la seguente libreria **java.util.concurrent.TimeUnit**

# Generazione numeri random

Uno dei modi possibili per generare numeri casuali e' Math.random().

      long RandomTime = (long) ((long) NumeroDaCuiPartire + (Math.random() * NumeroMassimo));

Dove **NumeroDaCuiPartire** rappresenta il minimo valore da cui partire a sorteggiare (puo' essere sia una variabile che un valore gia' definito)

Mentre **NumeroDaCuiPartire** rappresenta il valore massimo che puo' uscire dal sorteggio (puo' essere sia una variabile che un valore gia' definito anche in questo caso)

# Concetto di variabile statica

Le variabili statiche, al contrario di quelle normali, vengono istanziate solo una volta quindi ne e' disponibile solo una istanza per tutta la classe in cui risiede.

Vengono usate per scambiare informazioni tra i thread in quanto, essendo statica e quindi non avendo copie, tutti i thread possono accendere a questo tipo di variabile.

Per dichiarare una variabile statica in Java:

    (ModificatoreDiAccesso) static TipoVariabile NomeVariabile;

Dove **ModificatoreDiAccesso** sarebbe la keyword che indica lo scope (esempio: public, private, protected), si puo' anche omettere

**TipoVariabile** sarebbe il tipo (esempio: int, String ecc)

**NomeVariabile** rappresenta il nome con cui poi richiamare la variabile.

# Utilizzo della notazione @Override

La notazione @Override, serve per sovrascrivere un metodo che e' stato ereditato da una classe o implementato da un interfaccia.

In questo modo, il metodo di cui è stato effettuato l'override è indipendente dal metodo della classe padre (da cui eredita)

Esempio:
   
          class ProvaPerGitHub implements Runnable //implementa un interfaccia, richiede l'implementazione di alcuni metodi 
          obbligatoriamente
           {

                  @Override //notazione override, indica al compilatore che deve sovrascrivere questo metodo implementato 
                  dall'interfaccia Runnable

                    public void run() { //nel run() della classe del thread
                    


                    }
           }