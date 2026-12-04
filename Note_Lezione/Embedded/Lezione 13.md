## The Serial Peripheral Interface (SPI)

La **SPI** (*Serial Peripheral Interface*) è un'interfaccia hardware di comunicazione progettata per interconnettere circuiti integrati (IC) a un microcontrollore (MCU) appartenenti alla **stessa scheda** (*same board*).

---

### Filosofia e connessioni

SPI è un'interfaccia **Master-Slave**:
- **Master**: è la "testa" della comunicazione ed è, in generale, un microcontrollore (MCU).
- **Slave**: tutti gli altri dispositivi (es. sensori) che rispondono alle sollecitazioni del Master.
![[Pasted image 20261204112125.png|474]]
Dispone di (almeno) **4 linee punto-punto unidirezionali**:
- **`SCK`** (*Serial Clock*): **Master → Slave**, il segnale di clock seriale generato dal Master.
- **`MOSI`** (*Master-Out-Slave-In*): **Master → Slave**, i dati seriali trasmessi dal Master verso lo Slave.
- **`MISO`** (*Master-In-Slave-Out*): **Slave → Master**, i dati seriali trasmessi dallo Slave verso il Master.
- **`SS`** (*Slave Select*): **Master → Slave** *(nota: nelle slide è presente un refuso testuale "Slave to Master", ma il segnale è pilotato dal Master come indicato dallo schema)*, un segnale logico usato per "svegliare" e selezionare il dispositivo Slave con cui comunicare.

---

### Segnali e temporizzazione (Signals and Timing)

Una **transazione SPI** segue sempre questa sequenza:
1. Il Master avvia la transazione portando la linea **`SS`** al livello logico **`0`** (attivo basso).
2. Il Master inizia a generare il segnale di clock sulla linea **`SCK`**.
3. A ogni colpo di clock (*clock tick*):
   - il Master pone un bit di dato sulla linea **`MOSI`**;
   - lo Slave pone un bit di dato sulla linea **`MISO`**.
4. Al termine della transazione, il Master riporta la linea **`SS`** al livello logico **`1`**.

![[Pasted image 20261204112226.png|487]]


---

### Significato dei bit di dato

- Concettualmente, la comunicazione è **basata su pacchetti** (*packet-based*).
- Un **pacchetto** è un insieme di bit il cui significato è **definito dal dispositivo Slave indirizzato**.
- Il numero di bit di un pacchetto può essere un multiplo di 8, ma **non è un requisito obbligatorio**.

---

### Esempio: il DAC MCP4921 / MCP4922
![[Pasted image 20261204112540.png|306]]
I chip **MCP4921** e **MCP4922** sono **DAC** (*Digital-to-Analog Converter*), ossia circuiti che ricevono un dato digitale e generano in uscita un segnale di tensione (`V_OUTA`) proporzionale al valore ricevuto.
- **MCP4921**: dispone di un solo canale di uscita.
- **MCP4922**: dispone di due canali di uscita.

L'interfaccia SPI dell'MCP4921 utilizza i seguenti segnali:
- **`CS`** (*Chip Select*, attivo basso $\overline{\text{CS}}$): nome alternativo per `SS`.
- **`SCK`**: *Serial Clock* proveniente dal Master.
- **`SDI`** (*Serial Data Input*): nome alternativo per `MOSI`.

#### Formato del pacchetto dati
![[Pasted image 20261204112835.png]]
Il pacchetto SPI inviato dal Master è composto da **16 bit**:
- **Primi 4 bit** (bit di configurazione del chip):
  - $\overline{A}/B$: selezione del canale di uscita (per l'MCP4922);
  - `BUF`: abilitazione del buffer sull'ingresso di riferimento $V_{\text{REF}}$;
  - $\overline{GA}$: controllo del guadagno (*gain*, fattore di proporzionalità);
  - $\overline{SHDN}$: bit di *shutdown* (spegne l'uscita).
- **Restanti 12 bit** (`D11`–`D0`): rappresentano il valore digitale da convertire con il DAC.

Poiché il chip non genera dati da restituire al Master, **non possiede una linea `MISO`**.

---

### Gestione di più Slave

Quando sul sistema sono presenti più dispositivi SPI, esistono due modalità principali di collegamento:
#### 1. Connessione in parallelo (*Parallel Connection*)
![[Pasted image 20261204113117.png|362]]

- Le linee **`SCK`**, **`MOSI`** e **`MISO`** sono cablate in comune tra tutti i dispositivi Slave.
- È presente una linea **`SS` dedicata per ciascun dispositivo** (`SS1`, `SS2`, ...).
- Quando il Master deve comunicare con uno specifico Slave, attiva (porta a `0`) la relativa linea `SS`.
#### 2. Connessione a cascata (*Daisy-Chain Connection*)
![[Pasted image 20261204113239.png|406]]
- Le linee **`MOSI`** e **`MISO`** sono collegate **in sequenza** (in cascata): `MOSI` del Master entra nel primo Slave, la cui `MISO` entra nel `MOSI` dello Slave successivo, fino all'ultimo Slave la cui `MISO` torna al Master.
- È presente **una sola linea `SS`** condivisa per tutti i dispositivi (oltre a `SCK`).
- I dispositivi devono supportare esplicitamente questo tipo di collegamento.
- Poiché tutti gli Slave sono coinvolti in ogni transazione, il pacchetto SPI deve contenere l'**indirizzo del dispositivo** con cui interagire.

---

### Polarità e fase del clock (`CPOL` e `CPHA`)

Il clock dell'interfaccia SPI può essere programmato per impostarne il comportamento mediante due parametri:
![[Pasted image 20261204113816.png|500]]
- **`CPOL`** (*Clock Polarity*): specifica lo **stato logico iniziale** (a riposo) del clock (`0` oppure `1`).
- **`CPHA`** (*Clock Phase*): specifica il **fronte di transizione del clock** utilizzato per **campionare** i dati (i dati cambiano quindi sul fronte opposto):
  - **`CPHA = 0`**: il dato viene campionato sul **primo fronte** del clock.
  - **`CPHA = 1`**: il dato viene campionato sul **secondo fronte** del clock.
![[Pasted image 20261204113954.png]]

#### Esempio: impostare `CPOL` e `CPHA` per il DAC MCP4921 / MCP4922

Osservando il diagramma temporale del pacchetto dell'MCP4921/MCP4922 (mostrato nella sezione precedente):
- Le frecce su `SCK` indicano che il DAC campiona ogni bit di `SDI` sul **fronte di salita** (*rising edge*) del clock.
- La linea `SCK` prima dell'inizio della trasmissione è disegnata sia bassa (linea continua) sia alta (linea tratteggiata), a indicare che il chip supporta **due configurazioni valide**:
  - **`CPOL = 0, CPHA = 0`** (*SPI Mode 0*): il clock a riposo è a **`0`**; il **primo fronte** è quindi il fronte di salita (`0 → 1`), su cui il DAC campiona il bit.
  - **`CPOL = 1, CPHA = 1`** (*SPI Mode 3*): il clock a riposo è a **`1`**; il primo fronte è di discesa (`1 → 0`), mentre il **secondo fronte** è quello di salita (`0 → 1`), su cui avviene il campionamento.

In entrambi i casi si ottiene il campionamento sul fronte di salita di `SCK` richiesto dal DAC (la scelta più comune è **`CPOL = 0, CPHA = 0`**).

---

### Confronto tra SPI e I²C

| Caratteristica                       | SPI                                                                                                 | I²C                                                                                             |
| :----------------------------------- | :-------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **Cablaggio (*Wiring*)**             | Almeno **4 linee** (`SCK`, `MOSI`, `MISO`, `SS`)                                                    | Solo **2 linee** (`SDA`, `SCL`)                                                                 |
| **Aspetti elettrici**                | Linee **punto-punto unidirezionali** (meno critiche)                                                | È un **bus** con linea **bidirezionale**, quindi elettricamente più critico rispetto a SPI      |
| **Velocità (*Speed*)**               | **Nessun limite teorico** di velocità (come regola pratica si suggerisce **1 Mbps**)                | Per caratteristiche elettriche, progettato fino a **400 Kbps**                                  |
| **Protocollo e indirizzamento**      | Non definisce un frame dati standard: ogni dispositivo ha il proprio formato dati                   | Definisce uno standard per l'indirizzamento dei dispositivi e mappa le funzionalità su registri |
| **Numero di dispositivi supportati** | Limitato dal numero di linee `SS` (connessione parallela) o dalla latenza (connessione daisy-chain) | Essendo un bus, non ha un limite teorico al numero di dispositivi interconnessi                 |
