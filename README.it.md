<p align="center">
  <img src="screenshots/cover.jpg" width="360" alt="DeLorean's Batocera Pflegecenter">
</p>

<h1 align="center">DeLorean's Batocera Pflegecenter</h1>

<p align="center">
  <a href="README.md">Deutsch</a> · <a href="README.en.md">English</a> · <b>Italiano</b>
</p>

<p align="center">
  <b>Controllare · Riparare · Configurare il NAS · Salvare i salvataggi · Fare pulizia</b><br>
  Tutto in un solo programma, direttamente in Batocera. Senza console e senza modificare file di configurazione a mano.<br>
  <i>Deutsch · English · Italiano — Versione 1.0 — Created by DeLorean23</i>
</p>

---

## Che cos'è il Pflegecenter?

("Pflegecenter" in tedesco significa "centro di cura".) È un programma per la **sezione Ports di Batocera**. Lo avvii come un gioco e lo usi con joypad, tastiera o mouse. Si occupa di tutto ciò che prima o poi dà problemi su un Batocera:

- **Controlla** il tuo Batocera e ti dice in parole semplici cosa non va e come risolverlo.
- **Configura la memoria per le ROM**, in particolare le cartelle di rete sul **NAS**, e registra tutto correttamente in Batocera.
- **Salva i tuoi salvataggi** e li ripristina quando serve, meglio su una chiavetta USB.
- **Fa pulizia**: immagini, video e manuali che non appartengono più a nessun gioco vengono trovati con anteprima ed eliminati in sicurezza.
- **Non fa nulla di nascosto.** Prima di ogni modifica c'è una conferma, un backup e la possibilità di annullare.

<p align="center">
  <img src="screenshots/it/02_hauptmenue.png" width="720" alt="Menu principale">
</p>

## I vantaggi principali

| | |
|---|---|
| **Semplice** | Niente console, niente editor, niente SSH. Tutto funziona con joypad, mouse o tastiera direttamente sullo schermo. |
| **Comprensibile** | Ogni messaggio ha una soluzione in linguaggio semplice, senza gergo tecnico. |
| **Sicuro** | Prima di ogni modifica viene fatto un backup. Ciò che elimini va prima nel cestino. Tutto si può annullare. |
| **Pensato per il tuo NAS** | Configuri la connessione al NAS in pochi passaggi. Lo strumento verifica che funzioni davvero. |
| **Adatto alla tua versione** | Il controllo BIOS conosce i requisiti delle versioni di Batocera dalla 39 alla 44. |
| **Multilingue** | Tedesco, inglese e italiano, a scelta al primo avvio. |

---

## Installazione

1. Scarica lo ZIP (in **Releases**) e decomprimilo.
2. Copia il **contenuto della cartella `ports`** nella cartella Ports del tuo Batocera: `/userdata/roms/ports`
3. In Batocera: **aggiorna l'elenco dei giochi**.
4. Nei **Ports** compare **"DeLorean's Batocera Pflegecenter"**. Avvialo, scegli la lingua, fatto.

> Lo strumento non cambia nulla prima della tua conferma. Il **Test rapido** legge soltanto e non modifica nulla.

<p align="center">
  <img src="screenshots/it/01_sprache.png" width="520" alt="Scelta della lingua">
</p>

### Comandi

| Tasto | Funzione |
|---|---|
| **A** | Conferma / apri |
| **B** | Indietro (annulla anche un inserimento) |
| **X** | Commuta, spunta, mostra la password |
| **Y** | Tastiera a schermo acceso / spento |
| **Start** | Fatto / avvia l'azione |
| **Select** | Seleziona tutto |
| **LB / RB** | Pagina su / giù |

Con la tastiera: **F1** = X, **F4** = Y, **Invio** ed **Esc**. Il mouse funziona ovunque.

---

## Tutto quello che sa fare

### 1. Test rapido e controlli singoli

Il **Test rapido** controlla in poco tempo tutto ciò che conta: sistema, memoria, BIOS, cartelle ROM, rete, permessi dei file e log. Il risultato è un elenco a semaforo: verde va bene, arancione è un avviso, rosso è un problema.

Premi A su **una riga qualsiasi** per i dettagli. Per ogni problema c'è una **soluzione passo dopo passo**. Anche sul verde c'è un "E adesso?" se puoi ancora fare qualcosa.

In **Controlli singoli** puoi avviare un gruppo a scelta: giochi e file (BIOS, cartelle ROM, emulatori), rete e NAS (rete, netplay, connessione al NAS), sistema ed errori (info di sistema, dischi, permessi, log) e test di grafica, audio e controller.

<p align="center">
  <img src="screenshots/it/03_schnelltest.png" width="720" alt="Test rapido con risultato a semaforo">
</p>

### 2. Controllare il BIOS: cosa manca, cosa è nel posto sbagliato

Molti emulatori funzionano solo con il file BIOS giusto, nella cartella giusta, con il contenuto giusto. Il Pflegecenter lo controlla per **tutti i sistemi**:

- Quali file BIOS **mancano**?
- Quali sono nella **cartella sbagliata**?
- Quali sono **presenti ma errati o danneggiati**?
- Il tutto **in base alla tua versione di Batocera**, perché i requisiti cambiano da versione a versione.

Per ogni sistema vedi esattamente quale file va in quale cartella. La soluzione spiega cosa fare. C'è anche un **codice QR**: lo inquadri con il telefono e ottieni una ricerca già pronta sull'argomento.

> Lo strumento **non scarica mai** file BIOS e non li modifica. Ti dice solo cosa manca.

<p align="center">
  <img src="screenshots/it/05_bios_liste.png" width="48%" alt="Controllo BIOS">
  <img src="screenshots/it/06_bios_loesung.png" width="48%" alt="Soluzione per un file BIOS">
</p>

*(Gli esempi mostrano un Batocera senza file BIOS. Sul tuo dispositivo vedi cosa manca lì.)*

### 3. Configurare la memoria per le ROM, soprattutto il NAS

Nel normale menu di Batocera è faticoso impostare una cartella di rete per le ROM. Bisogna modificare i file di configurazione a mano, e basta un errore di battitura perché non parta più nulla. Il Pflegecenter se ne occupa al posto tuo:

- **Guida "Cosa fa per me?"** spiega disco interno, USB, SMB e NFS con pro e contro.
- **Rete: SMB (condivisione Windows, NAS)** è il modulo per il tuo NAS: server, condivisione, nome utente, password e versione SMB. La password resta nascosta.
- **Rete: NFS** per server Linux e alcuni NAS.
- **Chiavetta USB / disco esterno** con scelta dell'unità, a richiesta con formattazione.
- **Disco interno** come via di ritorno alle impostazioni standard.
- **Comando di mount proprio** per utenti esperti.

Lo strumento **verifica davvero la connessione** prima di registrare qualcosa. Poi scrive l'impostazione in Batocera, **con backup** e possibilità di annullare. Se il tuo Batocera conosce già un NAS, **lo strumento compila il modulo da solo**, anche se era stato configurato con un comando di mount proprio.

Dopo la modifica lo strumento chiede se riavviare **Batocera completamente e in modo pulito**. Viene sempre riavviato l'intero sistema, mai solo l'interfaccia.

<p align="center">
  <img src="screenshots/it/07_rom_speicher.png" width="48%" alt="Configura memoria ROM">
  <img src="screenshots/it/08_nas_formular.png" width="48%" alt="Modulo NAS (dati di esempio)">
</p>

*(Nell'immagine ci sono solo dati di esempio.)*

### 4. Cercare in rete: trovare NAS e condivisioni

Non conosci l'indirizzo del tuo NAS? Nessun problema. Il Pflegecenter **cerca nella tua rete domestica** (solo in lettura, solo la tua rete) e mostra tutti i dispositivi:

- **Router, NAS, PC Windows, telefoni, TV e stampanti** vengono riconosciuti e nominati.
- I **dispositivi con condivisioni** sono segnati in verde.
- Un clic mostra le **condivisioni e le loro cartelle**. Se il dispositivo chiede un accesso, lo strumento chiede nome utente e password. Questi vengono **usati solo per la richiesta e non salvati**.
- Un clic su una condivisione o cartella **compila il modulo NAS per te**. Devi solo confermare e non digiti nessun indirizzo IP.

<p align="center">
  <img src="screenshots/it/09_netzwerk_scan.png" width="720" alt="Cerca in rete (dispositivi di esempio)">
</p>

### 5. Salvare e ripristinare i salvataggi

La **gestione salvataggi** mostra tutti i sistemi con salvataggi e li salva in **un unico file ZIP**, per tutti i sistemi o solo per quelli che scegli. Nel ripristino scegli il backup e i sistemi da riportare indietro.

Scegli sempre tu **dove** salvare: chiavetta USB, NAS o un'altra cartella.

<p align="center">
  <img src="screenshots/it/11_spielstaende.png" width="48%" alt="Gestione salvataggi">
  <img src="screenshots/it/12_spielstaende_ziel.png" width="48%" alt="Scegliere la destinazione del backup">
</p>

#### Perché il backup su chiavetta USB o NAS?

Un backup sullo **stesso disco** del tuo Batocera non serve se proprio quel disco si guasta o se reinstalli Batocera. Il backup sarebbe perso insieme al resto. Per questo lo strumento mostra per primi i **supporti esterni** (chiavetta USB) e **il tuo NAS**. Il disco di sistema è disponibile, ma segnato come **"sconsigliato"**.

I backup dei file di avvio di Batocera vengono salvati **anche sulla partizione di boot**. Puoi **leggerli su un PC Windows**, e una pagina di aiuto spiega cosa fare **se Batocera non parte più**.

### 6. Gestire i backup

In **Gestisci backup** vedi tutto in un posto solo: backup dei salvataggi, backup di avvio, backup per annullare, rapporti e cestino, ciascuno con dimensione, data e posizione. Scegli tu cosa eliminare. Lo strumento chiede prima, perché **ciò che viene eliminato definitivamente non si può ripristinare**.

<p align="center">
  <img src="screenshots/it/13_backup_manager.png" width="720" alt="Gestisci backup">
</p>

### 7. Scanner di pulizia: trovare ed eliminare in sicurezza i file orfani

Col tempo si accumulano **immagini, video e manuali** il cui gioco non c'è più, oltre a **voci morte nei file gamelist.xml**. Lo scanner di pulizia li trova:

- Scegli tu **quali sistemi** scansionare. Non viene modificato nulla finché non confermi.
- La scansione riconosce le ROM anche **nelle sottocartelle** e con **dieresi e accenti**, così nulla viene segnalato come orfano per errore. È pensato anche per **collezioni molto grandi**.
- Se il tuo NAS è registrato ma al momento non è connesso, **lo strumento non scansiona**, così nulla viene segnalato come orfano per sbaglio.

**Vedi ogni file prima di eliminarlo:** quando selezioni un file nell'elenco, una finestra a destra mostra l'**anteprima**: l'immagine, un fotogramma del video o l'inizio di un testo, più dimensione, posizione e il **motivo** per cui il file è considerato orfano.

- **"Tutti: Immagini"** e **"Tutti: Video"** aprono con A l'elenco di **tutti i sistemi**. Spunti solo con X o con la casella.
- Nell'elenco di un sistema, una spunta su **Video** mostra solo i video, una spunta su **Immagini** solo le immagini. Senza spunte o con tutte le spunte vedi tutto.
- Prima di fare pulizia lo strumento mostra un **riepilogo con esempi**. Con **"Prima guarda"** controlli ancora una volta i file spuntati.
- Tutto va prima nel **cestino**. Solo dopo decidi se svuotarlo.

<p align="center">
  <img src="screenshots/it/14_scanner_uebersicht.png" width="48%" alt="Scanner di pulizia: panoramica">
  <img src="screenshots/it/15_scanner_liste_vorschau.png" width="48%" alt="Elenco con anteprima">
</p>
<p align="center">
  <img src="screenshots/it/16_scanner_filter_video.png" width="48%" alt="Filtro: solo video">
  <img src="screenshots/it/17_scanner_bestaetigung.png" width="48%" alt="Riepilogo prima della pulizia">
</p>

### 8. Vedere i log

Al posto di SSH e console: **tutti i file di log di Batocera** si leggono nello strumento, con scorrimento e **ricerca**. I file sospetti sono in alto, gli errori sono segnati in rosso. **Le password sono nascoste.**

<p align="center">
  <img src="screenshots/it/18_logs_liste.png" width="720" alt="File di log">
</p>

### 9. Rapporto e ricerca online degli errori

- **Crea rapporto:** con un clic salva tutti i risultati come file di testo, utile per forum e richieste di aiuto. **Password, indirizzi IP e nomi vengono oscurati.**
- **Cerca un errore online (codice QR):** scrivi un testo d'errore e ottieni un codice QR. Il tuo telefono apre con esso una ricerca già pronta. Anche qui i dati personali vengono prima rimossi.

### 10. Personalizzare (Modifiche)

In **Modifiche** cambi Batocera, ogni volta con backup e possibilità di annullare:

- **Configurazione di boot**, **immagine e video di boot**
- **Salvaschermo**, **musica di sottofondo**, **temi**, **bezel**
- **Nascondere o eliminare sistemi**
- **Cestino** per tutto ciò che lo strumento ha rimosso
- **Scanner di pulizia** (vedi sopra)

### 11. Disinstallare

Il Pflegecenter si può **rimuovere completamente**. Prima di decidere mostra esattamente cosa **viene eliminato** (programma, voce nei Ports con copertina, impostazioni, file temporanei) e cosa **resta** (i tuoi backup, ROM, salvataggi, file BIOS). A richiesta i tuoi backup restano.

<p align="center">
  <img src="screenshots/it/20_deinstallieren.png" width="720" alt="Disinstallare">
</p>

---

## Sicurezza

- **Non succede nulla senza la tua conferma.** Il Test rapido e tutti i controlli sono solo in lettura.
- **Prima di ogni modifica** ai file di Batocera viene fatto un backup, e c'è una **lista per annullare**.
- **Ciò che elimini** va prima nel **cestino**.
- Le **credenziali** (NAS, Wi-Fi) vengono salvate solo se lo vuoi, e **oscurate** nei log e nei rapporti.
- Lo strumento **non scarica file BIOS** e **non modifica mai le tue ROM**.

## Note

- Sviluppato per **Batocera dalla 39 alla 44**.
- La traduzione italiana è in parte automatica. I miglioramenti sono benvenuti.
- Segnala errori o desideri come **issue** e allega il **rapporto** dello strumento (password e indirizzi IP sono oscurati).

---

<p align="center"><b>Created by DeLorean23</b></p>
