Il display nella board attualmente montata nel nostro STM32 è un display che mette a disposizione 4 cifre (ognuna delle quali composta da 7 segmenti) e ognuno con un possibile punto decimale. In totale abbiamo quindi 8 Led per ogni cifra per un totale di 32 output a disposizione.
![[Pasted image 20261114151338.png|350]]

Ognuno di questi segmenti è associato ad una lettera dell'alfabeto come segue:
![[Pasted image 20261114151518.png|118]]

Naturalmente, collegare ogni led ad una porta specifica fa sì che si occupino 32 porte e ciò è un grosso dispendio. Per evitare ciò, si utilizza un collegamento a *matrice* già spiegato in [[Embedded/Lezione 6|Lezione 6]] che funziona come segue:
- **Linee dei segmenti (Bus Dati):** I pin indicati nella parte superiore (PC9 per il segmento 'a', PC10 per 'b', ecc.) sono cablati in parallelo su tutte le 4 cifre. Se, ad esempio, invii un segnale logico alto al pin PC9, la corrente arriva al segmento 'a' di _tutte e quattro_ le cifre simultaneamente.
- **Linee delle cifre (Selettori di Enable):** I 4 pin indicati nella parte inferiore (PB12, PA11, PC5, PA12) fungono da interruttori di accensione per le singole cifre. Permettono di chiudere il circuito verso massa solo per la cifra desiderata.
Grazie a questa topologia incrociata, il microcontrollore impiega solamente 12 pin totali (8 per i segmenti + 4 per le cifre) invece dei 32 pin che sarebbero richiesti con un pilotaggio diretto.
![[Pasted image 20261114152350.png|294]]

Esempio di codice per scrivere 0 nella prima e nell'ultima cifra:
![[Pasted image 20261114152531.png|437]]

Per rappresentare lettere su questo display, dobbiamo mappare il codice ASCII di ogni carattere ad un bit pattern:
![[Pasted image 20261114152703.png|439]]

Un modo adottato dal professore per creare delle funzioni semplici per utilizzare il display è quello del mapping:
- Viene creata una Look-Up Table (tabella di conversione) tramite l'array `character_table`. Il codice ASCII del carattere che si desidera stampare viene utilizzato come indice dell'array. L'elemento contenuto in quella posizione è un numero esadecimale a 8 bit (es. `0xfc` per lo '0') che rappresenta la configurazione esatta dei segmenti da accendere o spegnere.
  ![[Pasted image 20261114153137.png]]
- La funzione `display_putc` preleva il pattern di bit dalla tabella e lo analizza. Utilizza l'operatore bit a bit AND (`&`) con delle maschere esadecimali decrescenti (`0x80`, `0x40`, `0x20`, ecc.) per isolare e verificare un bit alla volta. Se il bit verificato è 1 (l'espressione `!= 0` è vera), la funzione richiama `GPIO_Write` per impostare a 1 la porta e il pin relativi a quel segmento; se è 0, imposta il pin a 0. Questo processo viene eseguito sequenzialmente per tutti gli 8 segmenti (dalla 'a' alla 'h').
![[Pasted image 20261114153211.png|603]]
- La funzione `digit_on` stabilisce fisicamente su quale delle quattro cifre verranno visualizzati i segmenti preparati allo step precedente. Attraverso il blocco `switch(digit)`, individua il caso corrispondente alla cifra desiderata (0, 1, 2 o 3). Assegna il valore passato dal parametro `on_off` (solitamente 1 per accendere, 0 per spegnere) al pin GPIO di quella specifica cifra, assicurandosi contemporaneamente di forzare a 0 (spenti) i pin delle altre tre cifre.
![[Pasted image 20261114153300.png|307]]

è possibile utilizzare un approccio parametrico per compattare questa parte di codice. Infatti, riprendendo il codice originale di `display_putc`. Si nota che per ogni segmento (da 'a' ad 'h') viene ripetuto lo stesso identico blocco logico: un `if` che controlla una specifica maschera di bit (`0x80`, `0x40`, ecc.) e, a seconda del risultato, scrive su una specifica porta GPIO (es. `GPIOC`) e su uno specifico pin (es. `9`). 
Dunque per eliminare questa ridondanza, viene creata una struttura dati personalizzata in C, chiamata `t_segment`. Questa struttura raggruppa le tre informazioni necessarie per pilotare un singolo segmento: il `pattern` (la maschera di bit), la porta GPIO (`port`) e il numero del `pin`. Viene quindi inizializzato un array `segment_table` di 8 elementi (uno per segmento), popolato con i valori esatti estratti dai precedenti blocchi `if` (ad esempio, il primo elemento è `{0x80, GPIOC, 9}` per il segmento 'A').
![[Pasted image 20261114154011.png|292]]
Grazie all'introduzione dell'array `segment_table`, la lunga sequenza di `if` nella funzione `display_putc` viene sostituita da un semplice ciclo `for` che itera 8 volte. Ad ogni iterazione, il ciclo estrae i dati del segmento corrente dall'array (tramite il puntatore `s = &segment_table[i]`) e utilizza la maschera, la porta e il pin contenuti nella struttura per eseguire l'operazione AND bit a bit e la successiva scrittura tramite `GPIO_write`
![[Pasted image 20261114154139.png|371]]

Poiché è impossibile mandare ad una cifra A e all'altro B (per come funziona il collegamento a matrice), si fa uso della tecnica del *multiplexing temporale*:
- **Interrupt ad alta frequenza:** Si definisce un timer hardware configurato per generare un interrupt con una frequenza molto elevata (periodo inferiore a 1 millisecondo).
- **Logica dell'Interrupt:** Ad ogni scatto del timer, la routine di interrupt spegne la cifra attualmente attiva, prepara i pin dei segmenti per il carattere della cifra successiva e, infine, accende quest'ultima.
- **Buffer a 4 elementi:** Per coordinare le operazioni, è necessario allocare in memoria un buffer di quattro elementi, il cui scopo è contenere i caratteri che devono essere visualizzati su ciascuna cifra.
- **Separazione dei task:** Il programma utente principale si occupa esclusivamente di scrivere i caratteri all'interno di questo buffer; sarà poi l'interrupt handler a farsi carico dell'aggiornamento fisico e continuo del display in background.

![[Pasted image 20261114154402.png|506]]
