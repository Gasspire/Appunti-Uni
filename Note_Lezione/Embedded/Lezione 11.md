## Analog to Digital Converter

È un circuito che converte un segnale analogico in input e fornisce al software una variabile intera.
![[Pasted image 20261127112217.png|380]]

Semplicemente tramite una funzione associamo ad un valore continuo un valore "discreto".
![[Pasted image 20261127112321.png|448]]

![[Pasted image 20261127112911.png|489]]

### Basic working scheme

L'ADC è un **circuito sequenziale** che esegue la conversione attraverso una sequenza di passi (usando un circuito di *Sample and Hold* e una logica di conversione):

1. **Sample**: il segnale viene *campionato* chiudendo l'interruttore e caricando il condensatore (il condensatore funge da "memoria" per quella misurazione); la durata di questa fase è indicata come $T_{samp}$.
2. **Conversion**: l'interruttore viene aperto (l'interruttore viene aperto per evitare errori dovuti a nuove cariche) e il segnale campionato viene *convertito*; il risultato viene memorizzato nella variabile a 16 bit. La durata di questa fase è indicata come $T_{conv}$. 
3. **End-of-conversion**: viene impostato un apposito bit per segnalare che l'operazione è stata completata.

 **Perché serve un clock dedicato per l'ADC?**
Essendo un circuito sequenziale, l'ADC ha bisogno di un clock per scandire le fasi di campionamento e conversione (le cui durate $T_{samp}$ e $T_{conv}$ sono espresse in cicli di clock). Inoltre la parte analogica (carica del condensatore e comparatori) non può lavorare alla stessa frequenza della CPU (es. 84 MHz su STM32F401): il clock dell'ADC viene quindi derivato da quello di sistema tramite un **prescaler** per rispettare la frequenza massima supportata.
![[Pasted image 20261127113154.png|572]]

### ADC inputs

In generale, un ADC dispone di **diversi ingressi** (`ADCIN_0`, `ADCIN_1`, ..., `ADCIN_n`), ma è possibile selezionare **un solo ingresso (canale) alla volta** per la conversione tramite un **multiplexer**.

Per eseguire una conversione, il software deve:
- **Selezionare il canale di input** da convertire;
- **Avviare la conversione** (impostando un apposito bit in un SFR);
- **Attendere la fine della conversione** (controllando un apposito bit in un SFR — polling), **oppure**
- **Essere notificato** della fine della conversione tramite una **IRQ** (interrupt).

![[Pasted image 20261127113728.png|407]]

Nel nostro **STM32F401** è presente un solo ADC (`ADC1`), che dispone di **16 canali analogici** (`ADC1_IN0` – `ADC1_IN15`) ma può convertirne **uno alla volta** (selezionato tramite multiplexer).
Gli ingressi dell'ADC condividono i pin con le porte GPIO: quando un pin GPIO viene configurato come **canale di input analogico**, non può più essere usato come I/O digitale.
![[Pasted image 20261127113842.png|480]]

Sulla nostra **Nucleo64 Addon Board**, i due potenziometri (*trimmer*) sono collegati ai pin:
- `PC0` → `ADC1_IN10`
- `PC1` → `ADC1_IN11`

Negli MCU STM32F4xx gli ADC hanno una **risoluzione configurabile**:
- **6 bit**, intervallo `[0, 63]`
- **8 bit**, intervallo `[0, 255]`
- **10 bit**, intervallo `[0, 1023]`
- **12 bit**, intervallo `[0, 4095]`

Il risultato della conversione viene salvato in un registro a **16 bit** e può essere **allineato a sinistra** (*Left-Aligned*) oppure **a destra** (*Right-Aligned*), ad esempio a 12 bit:
- **12 bit Left-Aligned**: `b11 b10 b9 b8 b7 b6 b5 b4 | b3 b2 b1 b0 0 0 0 0`
- **12 bit Right-Aligned**: `0 0 0 0 b11 b10 b9 b8 | b7 b6 b5 b4 b3 b2 b1 b0`

**Perché il registro è a 16 bit con bit a 0 e la risoluzione massima è 12 bit?**
- **Bit a 0**: i registri hanno dimensioni standard (8, 16, 32 bit), quindi per memorizzare fino a 12 bit serve un registro da 16 bit; i bit inutilizzati vengono riempiti con `0` (*Right-Aligned* per leggere direttamente l'intero `[0, 4095]`, *Left-Aligned* se si vuole leggere facilmente solo il byte alto o usare il valore normalizzato).
- **Massimo 12 bit**: su `3.3 V`, a 12 bit uno step vale circa $0.8\text{ mV}$, mentre a 16 bit varrebbe $\approx 50\ \mu\text{V}$, ben sotto il rumore elettrico generato dalla logica digitale interna al microcontrollore (oltre a richiedere hardware molto più complesso, lento e costoso).

**Quando usare Right-Aligned vs Left-Aligned?**
- **Right-Aligned** (`ADC_ALIGN_RIGHT`): uso standard, quando il risultato viene trattato come un **numero intero** nell'intervallo `[0, 2^NBITS - 1]` (es. `[0, 4095]` a 12 bit).
- **Left-Aligned** (`ADC_ALIGN_LEFT`): usato nella rappresentazione in **virgola fissa (fixed-point)** nell'intervallo $[0, 1)$, immaginando la virgola prima del bit più significativo (`0.b11 b10 ... b0 0 0 0 0`). Gli zeri a destra non cambiano il valore (solo la precisione), rendendo il risultato **indipendente dalla risoluzione** scelta (utile in algoritmi DSP/controllo) o comodo se si vuole leggere direttamente solo il byte alto.

### Interfaccia software e funzioni `stm32_unict_lib`

Ogni ADC dispone di diversi **SFR** (*Special Function Registers*), accessibili tramite variabili globali chiamate `ADCx` (sul nostro STM32F401 è presente solo `ADC1`) di tipo `ADC_TypeDef *`, ossia puntatori a una struct i cui campi rappresentano gli SFR dell'ADC.

Le funzioni fornite dalla libreria `stm32_unict_lib` sono:

1. **Inizializzazione dell'ADC**:
   ```c
   void ADC_init(ADC_TypeDef * adc, int res, int align);
   ```
   - `adc`: il circuito ADC (es. `ADC1`)
   - `res`: risoluzione in bit (`ADC_RES_6`, `ADC_RES_8`, `ADC_RES_10`, `ADC_RES_12`)
   - `align`: allineamento dei bit (`ADC_ALIGN_RIGHT`, `ADC_ALIGN_LEFT`)

2. **Configurazione dell'ingresso analogico**:
   ```c
   void ADC_channel_config(ADC_TypeDef * adc, GPIO_TypeDef * port, int pin, int chan);
   ```
   - `adc`: il circuito ADC
   - `port`: la porta GPIO del pin di input (es. `GPIOC`)
   - `pin`: il numero del pin GPIO (es. `0`)
   - `chan`: il canale ADC associato a quel pin (es. `10`)

3. **Accensione e spegnimento dell'ADC**:
   ```c
   void ADC_on(ADC_TypeDef * adc);
   void ADC_off(ADC_TypeDef * adc);
   ```

4. **Selezione del canale da convertire**:
   ```c
   void ADC_sample_channel(ADC_TypeDef * adc, int chan);
   ```

5. **Avvio di campionamento e conversione** (sul canale selezionato):
   ```c
   void ADC_start(ADC_TypeDef * adc);
   ```

6. **Controllo di fine conversione**:
   ```c
   int ADC_completed(ADC_TypeDef * adc);
   ```

7. **Lettura del valore convertito**:
   ```c
   int ADC_read(ADC_TypeDef * adc);
   ```

