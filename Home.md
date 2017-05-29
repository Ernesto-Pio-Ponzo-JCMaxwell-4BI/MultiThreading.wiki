# concetti imparati
In questo esercizio ho imparato  a creare e usare i THREAD,come generare numeri random,cosa sono i monitor e cosa molto importante confrontarmi su github con i miei compagni di classe.
# thread
Un thread è una sequenza di istruzioni di un programma in corso di esecuzione. Praticamente il flusso esecutivo di un un processo viene scomposto in più più flussi concorrenti .


# monitor
I monitor sono oggetti che gestiscono attività di coordinamento e di accesso alle variabili tra più THREADs.
Nei monitor il programmatore definisce la regione critica mentre il compilatore inserisce il codice necessario al controllo degli accessi.
Un monitor:
-protegge i dati da accessi poco strutturati;
-garantisce che i dati condivisi siano elaborati solo  attraverso interfacce ben definite.
Quindi il monitor definisce la regione critica e mette a disposizione sottoprogrammi che possono accedere a variabili e strutture dati interne a esso: un solo processo(o thread) alla volta può essere attivo entro il monitor e può quindi richiamare queste procedure (in questo caso si dice che il processo è nel monitor).
Un thread che richiama una procedura di monitor,quando ce ne già un'altro nel monitor,viene bloccato su un' opportuna coda associata al monitor e quando un thread si blocca all'interno del monitor,un'altro thread deve poter accedere al monitor.

