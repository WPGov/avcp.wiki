# ANAC XML Bandi di Gara

Questa pagina raccoglie le istruzioni di installazione, utilizzo e risoluzione dei problemi più frequenti del plugin **ANAC XML Bandi di Gara**.

---

### Problemi Frequenti

- **Le voci dei bandi mostrano “Errore 404”**  
  Vai su *Impostazioni > Permalink* e aggiorna i permalink.

- **Gli archivi dei bandi mostrano “Errore 404”**  
  Se il problema persiste anche dopo aver creato una voce e aggiornato i permalink, è possibile che il tema in uso non supporti tassonomie o *custom post type*.

- **Non riesco a creare un bando**  
  Verifica che l’opzione *Ruoli & Permessi* in *WPGov.it > ANAC XML Bandi di Gara* sia **disabilitata**.  
  Spesso viene abilitata per errore: una volta mappate le capacità di ANAC XML Bandi di Gara, devono essere riconfigurate manualmente per evitare malfunzionamenti.

---

### Installazione

1. Da *Plugin > Aggiungi nuovo*, cerca **ANAC** e installa il plugin.  
2. Attiva il plugin.  
3. Configura le opzioni da *WPGov.it > ANAC XML Bandi di Gara*.  
4. Crea una pagina dedicata e inserisci lo shortcode.  

---

### Shortcode

Il plugin non si limita a generare il file XML per la trasmissione ad ANAC, ma consente anche di soddisfare l’obbligo di pubblicazione sul sito istituzionale.  

Shortcode disponibili:  

---

`[gare]`
`[gare anno="2013"]`


- `[gare]` mostra la tabella con tutti i bandi scaricabili e modificabili.  
- `[gare anno="2013"]` mostra solo i bandi relativi all’anno specificato.  

---

### System Check-Up

Il plugin include una funzione di auto-diagnostica che verifica il corretto funzionamento del sistema. I controlli eseguiti sono:  

- Presenza della cartella **/avcp** (creata durante l’attivazione).  
- Permessi di lettura/scrittura della cartella **/avcp**.  
- Presenza del file **index.php** nella cartella (copiato dal pacchetto del plugin).  
- Accessibilità pubblica del link alla cartella **/avcp**.  

Se tutti i test hanno esito positivo, viene mostrato “OK”.  
In caso contrario, il sistema segnala un problema critico.  

Per risolvere:  
- Disattiva e riattiva il plugin per ricreare la cartella e i file necessari.  
- Esegui nuovamente il *System Check-Up* per verificare che gli errori siano stati corretti.  
