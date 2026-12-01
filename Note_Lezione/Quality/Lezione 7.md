## Docker

Virtualizza un sistema operativo riutilizzando il kernel del sistema operativo di base. Il kernel adottato da Docker è il Kernel Linux, dunque su windows e mac in genere si scarica il linux kernel. 

Cosa vuol dire containerizzare un software?

Si definisce la docker image su Dockerfile che ci dice come installare e cosa installare le dipendenze del nostro software. Si crea dunque la docker image che ci permetterà di installare il nostro software in qualunque altra macchina che abbia docker. 

Creata l'immagine si possono istanziare più container.
Il container di base viene istanziato identico all'immagine. Dentro un container, dunque, non è ideale inserire storage persistente salvo utilizzare dei Volume.

