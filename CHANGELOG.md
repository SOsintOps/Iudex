# Registro delle modifiche

## Da rilasciare

### Errori di rete con il motivo, FAQ sulle VPN e sui dati del .deb
- **Correzione**: un errore di rete senza testo (per esempio un tempo scaduto) dava il messaggio
  «errore di rete: » senza motivo. Ora il messaggio dice sempre il tipo: «errore di rete: tempo
  scaduto (ReadTimeout)».
- FAQ corretta: il server della Corte risponde dalle uscite VPN in Italia (provate quelle di
  Proton VPN); può non rispondere da un'uscita all'estero. Prima la FAQ diceva che non risponde
  alle VPN commerciali. Stessa correzione in installazione e nella pagina su Normattiva.
- FAQ nuove: «errore di rete» dall'estero o dalla rete mobile senza VPN; dove sono i dati dopo il
  passaggio dai sorgenti al pacchetto `.deb`, e come portarli.

### Correzione dei testi (modulo comune)
- Modulo nuovo `iudex.correzione`: corregge con regole fisse, senza modelli, i difetti di forma dei
  testi delle sentenze (spazi dentro le parole, sillabazione di fine riga, date incollate,
  virgolette tipografiche, spazi doppi). Ogni unione ha una prova; lettere e cifre restano sempre
  identiche, altrimenti il testo resta com'è. Il vocabolario lo passa chi chiama. Per ora nessun
  cambio per chi usa Iudex: il testo mostrato resta quello della Corte.

## 0.11.0 — 2026-11-17

Linux: pacchetto corretto per le distribuzioni recenti, pacchetto `.deb`, finestra di avviso.

### Linux: Iudex si apre su ogni distribuzione recente
- **Correzione**: l'AppImage non si apriva su Ubuntu 24.04, 26.04 e altre distribuzioni recenti
  (col doppio clic non succedeva nulla; dal terminale diceva «richiede WebKitGTK» anche con
  WebKitGTK installato). Il pacchetto portava con sé librerie di sistema più vecchie (GLib, GTK,
  OpenSSL, SQLite…) che non andavano d'accordo con WebKitGTK del sistema. Ora tutte le librerie
  di sistema vengono dal sistema; nel pacchetto restano Python, i suoi moduli e poche librerie
  che il sistema può non avere. L'AppImage passa da circa 81 a 42 MB.
- **Pacchetto `.deb`** per Debian e Ubuntu: `sudo apt install ./iudex_amd64.deb` installa Iudex
  con le librerie necessarie e lo mette nel menu delle applicazioni; `sudo apt remove iudex` lo
  toglie e lascia i dati.
- **Finestra di avviso**: se la finestra non può aprirsi, Iudex dice la causa vera (manca
  WebKitGTK, WebKitGTK non si carica, nessuno schermo…) e il comando da usare, in una finestra
  di avviso oltre che sul terminale e nel registro. Nel registro anche «finestra aperta» e
  «pagina caricata».
- **Aggiornamento su Linux**: il pulsante è «Scarica». Dopo la verifica dello sha256, con il
  `.deb` Iudex mostra il comando `sudo apt install` da copiare; con l'AppImage mette il file
  nuovo accanto a quello in uso. Prima avviava la versione nuova accanto a quella aperta.
- I programmi aperti da Iudex (lettore PDF, browser) partono con l'ambiente del sistema.
- **Prova di avvio** a ogni rilascio: `.deb` e AppImage si aprono in contenitori Ubuntu 22.04,
  24.04, 26.04 e Debian 13; se una prova fallisce la release non si pubblica.
- Documentazione: sezione «Primo avvio su Linux» (quale file, AppImage eseguibile, FUSE,
  registro) in `docs/installazione.md` e nelle FAQ; comandi completi per i sorgenti su Linux;
  `python3-gi` non serve più per l'AppImage; tolte le indicazioni per Fedora, mai provata.

## 0.10.1 — 2026-11-10

### Scheda della sentenza riusabile
- L'impaginazione della scheda (estremi, dispositivo in evidenza, riferimenti normativi come
  etichette, testo in paragrafi con i titoli delle sezioni, navigatore delle occorrenze) sta in
  `static/fascicolo-comune.js`, un modulo senza stato che anche altre app locali possono
  caricare per mostrare la sentenza nello stesso modo. Nessun cambiamento visibile in Iudex.

### Documentazione
- README: torna la sezione **Installazione** (Windows e Linux, con i comandi per l'AppImage)
  fra «Che cosa fa» e «Screenshot» (ex «Schermate»); forma esatta fra le funzioni;
  `docs/installazione.md` con i comandi completi per Linux.

## 0.10.0 — 2026-11-03

Forma esatta nella ricerca; README più corto con pagine dedicate; Smart App Control.

### Ricerca
- **Forma esatta**: casella sotto il campo delle parole (`esatta=1` nell'API e nel permalink,
  `forma_esatta` nel server MCP). Il motore della Corte confronta le parole per radice, quindi
  `"ferrari"` trova anche Ferrara e Ferraro, anche fra virgolette; con la forma esatta Iudex
  scarica tutti i risultati (50 per richiesta, con la consueta pausa, al più 500) e tiene solo
  quelli i cui brani evidenziati contengono le parole fra virgolette scritte esattamente così.
  Una frase di due parole è chiesta anche nell'ordine inverso (`"ferrari alessandro"`). In testa
  ai risultati il conteggio di partenza («7 su 141 trovati dal server»). Nuova FAQ, guida e
  promemoria della sintassi spiegano il comportamento del sito e la forma esatta.

### Documentazione
- README più corto, con indice e sezione Approfondimenti; le sezioni lunghe sono in pagine
  dedicate: `docs/installazione.md`, `docs/normattiva.md`, `docs/consultazione-sito.md`,
  `docs/sviluppo.md`.
- Da dietro una VPN: esclusione dal tunnel (*split tunneling*) per indirizzo IP, con tutti e
  tre gli indirizzi (`81.126.56.168` Corte di Cassazione, `147.78.212.26` API Open Data di
  Normattiva, `147.78.212.12` sito di Normattiva), in installazione e FAQ.
- Prima FAQ: Iudex non è uno strumento ufficiale della Corte.
- README, sezione «Progetti collegati»: Iudex e Acta Diurna sono applicazioni autonome che
  collaborano tramite il formato comune delle entità; nessuna richiede l'altra.
- Linguaggio tecnico-giuridico rivisto (tipi di provvedimento, motivazione e P.Q.M., date di
  deliberazione e deposito, valore legale della Gazzetta Ufficiale, art. 52 d.lgs. 196/2003);
  guida e FAQ allineate ai cinque strumenti MCP; `licenza.html` aggiornata.
- Smart App Control di Windows 11 blocca l'installer, il programma di disinstallazione e
  `Iudex.exe`, che non sono ancora firmati: nuova FAQ e nota in `docs/installazione.md`, con il
  rimedio (installazione dai sorgenti con il Python firmato di python.org; un ambiente virtuale
  creato dal Python scaricato da `uv` viene bloccato allo stesso modo).

### Sviluppo
- L'extra `dev` si installa anche su Windows: `followthemoney` (che richiede `pyicu`, senza
  pacchetti già compilati per Windows) solo fuori da Windows; il test sul modello FtM viene
  saltato su Windows e gira nella CI su Linux.

## 0.9.0 — 2026-10-30

Testo delle norme da Normattiva, link EUR-Lex, verifica delle citazioni dal server MCP,
riferimenti normativi letti correttamente.

### Normattiva
- Modulo `norme`: lettura del testo di un articolo dall'API Open Data di Normattiva
  (`api.normattiva.it`; dati dell'Istituto Poligrafico e Zecca dello Stato in licenza
  CC BY 4.0, "Fonte: Normattiva (IPZS)"). Un articolo per richiesta, con un limite di
  cortesia proprio (2 s fra due richieste, `IUDEX_INTERVALLO_NORMATTIVA`), pausa su 409/429
  e un solo nuovo tentativo quando la fonte non risponde: in quel caso il messaggio dice
  che Normattiva non è disponibile, mai che la norma non esiste. Codici (c.c., c.p.,
  c.p.c., c.p.p., Costituzione) letti dall'allegato dell'atto d'origine.
- Schema dell'archivio 7: cache delle norme lette da Normattiva, con le tabelle `atti`
  (estremi dell'atto, permanenti) e `norme` (testo dell'articolo: il testo vigente scade
  dopo 30 giorni, quello chiesto a una data precisa resta). Sono cache, non dati
  dell'utente: non entrano nell'esportazione dell'archivio. Prima della migrazione Iudex
  fa come sempre una copia di sicurezza in `backup/` se l'archivio ha già dati.
- API `GET /api/norma?tipo=&numero=&anno=&articolo=&vigenza=`: il testo di un articolo da
  Normattiva, prima dalla cache delle norme e solo se manca con una lettura dalla rete
  (`da_cache` lo dice). Parametri espliciti, nessuna deduzione: `numero` e `anno` servono
  per tutti gli atti salvo i codici (CC, CP, CPC, CPP, COST), l'articolo è un numero con il
  suffisso facoltativo ("2-bis"), la vigenza facoltativa è una data `AAAA-MM-GG`. Errori:
  400 parametri non validi, 404 quando Normattiva non ha l'articolo, 422 per gli atti che
  Normattiva non ha (leggi regionali, regolamenti UE, CEDU...), 429 con i secondi di pausa
  chiesti dalla fonte, 502 quando la fonte non risponde (mai "norma non trovata" in quel
  caso). Nessuna lettura anticipata: Iudex non chiede nulla a Normattiva se l'utente non
  apre un testo.
- Bottone **Testo** accanto ai riferimenti normativi della sentenza: apre sotto i
  riferimenti l'articolo letto da Normattiva (titolo dell'atto, numero e rubrica, testo a
  commi, note richiudibili, vigenza, legenda di `(( ))`, "Fonte: Normattiva (IPZS), CC BY
  4.0" e il link "Apri su Normattiva"). Compare solo dove il riferimento ha tutti i dati certi
  (campo nuovo `norma` nei riferimenti di `/api/sentenza`, gli altri campi non cambiano); una
  richiesta per clic, nessuna all'apertura della sentenza, nessun nuovo tentativo automatico
  dopo un errore. Il testo entra nella pagina solo come testo, mai come HTML. Nella scheda
  Stato le richieste a Normattiva e gli articoli in cache. Guida e FAQ aggiornate.
- Pannello Stato: statistiche proprie di Normattiva in `/api/stato` (`normattiva`:
  richieste fatte, pausa residua, intervallo minimo, norme in cache, ultime richieste).
  All'avvio Iudex toglie anche il testo vigente delle norme scaduto (oltre 30 giorni).

### EUR-Lex
- Link **EUR-Lex** accanto ai riferimenti a regolamenti e direttive UE e ai trattati (TUE,
  TFUE): apre l'atto in italiano su EUR-Lex nel browser, con il numero CELEX (per esempio
  `32016R0679` per il regolamento 2016/679); per i trattati il testo consolidato
  (`12016M/TXT`, `12016E/TXT`). Funzione `url_eurlex` nel modulo `norme`, che dà anche il
  link ELI (`/eli/reg/2016/679/oj/ita`); solo link, Iudex non chiede nulla a EUR-Lex. Il
  link compare solo dove numero e anno dell'atto sono certi (campo `norma_url_eurlex` nei
  riferimenti di `/api/sentenza`).

### Server MCP
- Due strumenti nuovi, in sola lettura. `leggi_norma` legge il testo di un
  articolo da Normattiva passando da `GET /api/norma` (riferimento come in una citazione,
  "art. 2043 c.c." o "art. 13 d.lgs. 196/2003", oppure i campi espliciti e la data di
  vigenza) e restituisce testo, vigenza, link e fonte. `verifica_citazioni` controlla fino a
  10 citazioni di sentenze della Cassazione per chiamata, anche nella forma con le virgole e
  la data ("Cass. civ., Sez. Un., 11 novembre 2008, n. 26972"): prima le sentenze già
  consultate su questo computer, poi una sola richiesta alla Corte per citazione; esiti
  esiste, non trovata, fonte non raggiungibile, fuori archivio (anno futuro o anteriore al
  2000, senza richieste) e non interpretabile. Quando la fonte non risponde la verifica
  risulta non fatta, mai negativa. Istruzioni del server e README aggiornati.
- Funzione `analizza_citazione` in `query.py`: estremi (archivio, numero, anno, sezione) di
  una citazione di Cassazione scritta a mano.

### Ricerca
- Indice locale del testo delle sentenze già salvate e ricerca `GET /api/locale/cerca`:
  trova un nome o una frase senza nessuna richiesta alla Corte, non scrive nel diario e
  serve anche ad altre app che usano Iudex. L'indice si costruisce da solo all'apertura
  (schema dell'archivio 6) e resta nel database locale.
- Ricerca per nome di persona o di società: ammessa, come ogni altra ricerca; FAQ e
  istruzioni del server MCP aggiornate.

### Esportazione
- Export **FollowTheMoney** delle sentenze consultate: ogni norma citata leggibile diventa
  un'entità `Document` (titolo "art. 2043 c.c.", editore Normattiva (IPZS) o EUR-Lex,
  lingua `ita`, link Normattiva per i codici e link EUR-Lex per regolamenti, direttive e
  trattati UE; nessun link per leggi e decreti, che richiederebbe una richiesta) collegata
  al `CourtCase` da un'entità `Documentation` con ruolo "norma citata". La stessa norma
  ha lo stesso id in tutte le sentenze e compare una volta sola nel file. Lettura stretta,
  come per il bottone Testo: i riferimenti incompleti restano solo fra le `keywords`, che
  non cambiano, come tutte le entità già esportate. Funzione `norma_citata` nel modulo
  `norme`, senza rete.

### Correzioni
- Riferimenti normativi delle sentenze letti correttamente: i codici, che il CED indica come
  `COD` con il codice a parte, ora compaiono come "art. 2043 c.c." o "art. 380-bis c.p.c."
  (prima per esempio "art. 238 cod 309/1990"); numeri e anni degli atti, che il CED elenca
  solo dove ci sono, vanno all'atto giusto ("art. 73 d.P.R. 309/1990"); i suffissi bis, ter...
  non si perdono più. Quando l'abbinamento fra atto, numero e articolo non è certo, Iudex
  mostra l'atto senza il numero o l'articolo invece di un riferimento sbagliato. Il testo
  dei riferimenti cambia di conseguenza, anche nelle esportazioni.
- La cronologia mette prima la ricerca più recente anche quando due ricerche cadono nello
  stesso istante.
- Windows: avviato dai sorgenti, Iudex ha sulla barra un'identità separata
  (``SOsintOps.Iudex.Sviluppo``), così non si confonde con l'app installata.
- Server MCP: la riga di avvio `Iudex MCP <versione>` va su stderr e non più su stdout, che in
  trasporto stdio è il canale JSON-RPC (i client la segnalavano come messaggio non valido).

### Documentazione
- FAQ nel formato comune ai progetti SOsintOps (indice delle domande, una domanda per
  titolo), in `docs/faq.md` e nella pagina Domande frequenti dell'app.
- README: sezione Normattiva (bottone Testo, strumento `leggi_norma`, fonte e licenza
  CC BY 4.0, limiti) e sezione MCP con i cinque strumenti. CONTRIBUTING: ritmo delle
  richieste anche per Normattiva e nota sull'installazione di PyICU su Windows. Software
  simili: mcp-legal-it aggiornato dopo la prova del 30 ottobre 2026. Guida: il link EUR-Lex
  c'è già, anche per TUE e TFUE.

### Sviluppo
- `followthemoney` (e `tzdata` su Windows) fra le dipendenze `dev`; i test
  verificano schemi e proprietà dell'export con il modello FtM reale.

## 0.8.1 — 2026-10-28

Riordino del repository e una correzione.

### Correzioni
- Windows: sulla barra delle applicazioni la finestra aveva l'icona di Python quando Iudex
  partiva dai sorgenti (`pythonw.exe`). Ora Iudex dichiara la sua identità
  (AppUserModelID `SOsintOps.Iudex`), la stessa dei collegamenti dell'installer: icona di
  Iudex e collegamento fissato che riapre Iudex. Vale anche per le altre app che usano la stessa finestra.

### Repository
- Codice nella cartella `src/` (layout `src`, consigliato per i pacchetti Python): i test
  girano sul pacchetto installato. Import, comandi e cartella dei dati non cambiano.
- `pyproject.toml` con autori, parole chiave, classificatori, collegamenti e licenza nel
  formato PEP 639.
- Codice di condotta (`CODE_OF_CONDUCT.md`) e modello "Proposta" per le richieste di funzioni.
- Il repository contiene solo il materiale per chi usa e sviluppa l'app: tolti piani di
  lavoro, avanzamento e liste di prova interne.

### Documentazione
- Domande frequenti: nuova sezione "Lo sviluppo" sull'uso dell'intelligenza artificiale.

## 0.8.0 — 2026-10-28

### Archivio
- Versione dello schema in `PRAGMA user_version` con migrazioni numerate; prima di migrare un
  database che contiene dati dell'utente se ne fa una copia in `backup/` (come promesso dalla
  0.7.0, finora non avveniva). Nuova tabella `impostazioni`.

### Impostazioni
- Nuova scheda Impostazioni (`GET/PUT /api/impostazioni`, modulo `iudex/preferenze.py`):
  conservazione dello storico, cartella e apertura dei PDF, modo dell'impronta del browser
  (rotazione giornaliera, fissa, personalizzata, personalizzate a rotazione). Le scelte si
  salvano nell'archivio; `IUDEX_IMPRONTA`, se impostata, vince e la scheda mostra il campo
  bloccato.
- Impronte del browser: oltre alla rotazione giornaliera delle predefinite, una predefinita
  fissa, una personalizzata o le personalizzate a rotazione (con o senza le predefinite).
  Un'impronta personalizzata (nome, User-Agent, Accept-Language, `sec-ch-ua` facoltativo) si
  salva solo se è coerente: per Chrome ed Edge `sec-ch-ua` con la stessa versione dello
  User-Agent (ricavato se manca), per Firefox nessun client hint. "Prova" mostra gli header
  senza contattare la Corte (`POST /api/impronta/prova`); quando l'impronta cambia, la
  richiesta successiva riapre la sessione. `ClientSentenzeWeb` accetta `scegli_impronta`
  (senza, il comportamento di prima).
- Nome di questo computer modificabile nelle Impostazioni (compare negli export).
- Gli orari del tema scuro automatico passano dalla scheda Stato alla scheda Impostazioni
  (gruppo Aspetto).

### Interfaccia
- Voci del menu in alto più piccole di circa due punti (1,5 rem, 1,15 rem sotto i 1400 px),
  così ci stanno tutte, Impostazioni compresa.
- Le pagine di aiuto (guida, domande frequenti, versioni, software simili, licenza) hanno lo
  stesso menu dell'app: prima mostravano solo Ricerca, Cronologia e Help.

### Memoria delle ricerche
- Ogni pagina di risultati vista (anche servita dalla cache, anche con "Controlla novità") è
  un'esecuzione permanente con le sentenze mostrate e la loro posizione (tabelle `esecuzioni`
  e `risultati`, schema 3): Iudex sa da quale o quali ricerche è uscita ogni sentenza. La
  cronologia conta quante volte si è fatta una ricerca (`volte`, `prima_volta`). Cancellare
  una ricerca cancella anche le sue esecuzioni.
- Con "Conserva lo storico" spento non si registra niente: cronologia, diario, esecuzioni,
  consultate, testi e risposte in cache.

### Consultazioni
- Badge "già vista" nei risultati, nei preferiti e nelle novità delle ricerche salvate: al
  passaggio del mouse dice quante volte e l'ultima volta che la sentenza è stata aperta (testo
  o PDF), da quali ricerche e in quali ricerche precedenti è uscita. Il pannello di lettura
  elenca le ricerche in cui la sentenza è uscita.
- Diario: nuovo tipo di voce `pdf` (apertura del PDF), contato nei giorni.
- Un'apertura fallita (rete caduta, sentenza non trovata) non finisce più nel diario né fra le
  consultate: prima vi finiva e, con il badge, la sentenza risultava "già vista".
- Una sentenza consultata il cui testo è stato tolto dalla cache si riapre dalla risposta
  intera conservata, senza una nuova richiesta al server.

### PDF
- Il pulsante PDF passa da Iudex (`POST /api/pdf/{id}`): la prima volta scarica il PDF
  ufficiale (una richiesta, con lo stesso ritmo e la stessa sessione delle altre) e lo salva
  come `<id>.pdf` nella cartella dei PDF (tabella `pdf` con dimensione e sha256, schema 4),
  poi lo apre sempre dalla copia locale. Si mostra nel pannello di lettura (`GET /pdf/{id}`,
  solo file locali) o con il programma PDF del computer, come scelto nelle Impostazioni.
  Ogni apertura è una consultazione (voce `pdf` del diario).
- Cartella dei PDF: `pdf/` nella cartella dei dati, oppure quella scritta dall'installer in
  `installazione.ini` (`[pdf] cartella = ...`) o scelta nelle Impostazioni; cambiandola, i PDF
  già salvati si spostano nella nuova. La scheda Stato mostra quanti PDF sono salvati e dove.
- Con lo storico spento il PDF si apre da un file provvisorio cancellato alla chiusura.
- Il vecchio `GET /api/pdf/{id}` (redirect al sito della Corte) è stato tolto.

### Esportazione dello storico
- `GET /api/export/ricerche` e i pulsanti nella scheda Cronologia: CSV per Excel (UTF-8 con
  BOM, punto e virgola; per impostazione predefinita la tabella ricerca→sentenza, con
  consultazioni e PDF), JSONL completo, pacchetto ZIP con i quattro CSV, il JSONL, la risposta
  intera e il testo delle sentenze consultate e i PDF salvati.
- Ogni ricerca, esecuzione e voce del diario registra la macchina su cui è stata fatta (id
  stabile e nome del computer, tabella `macchine`) ed esecuzioni e diario hanno un id stabile
  (`uid`): schema 5, per unire gli archivi di più computer.
- L'export del diario non si ferma più a 5000 voci.

### Importazione dello storico
- Scheda Impostazioni, "Importa uno storico" (`POST /api/importa`): unisce allo storico di
  questo computer il pacchetto ZIP, il JSONL o una copia del database (`.sqlite`, anche di una
  versione vecchia, migrata a parte) di un altro Iudex, senza duplicati: macchine e `uid` di
  esecuzioni e diario, permalink delle ricerche, id delle sentenze consultate. Prima una copia
  di sicurezza; poi un riepilogo di quanto è stato aggiunto e di quanto era già presente.
- I PDF del pacchetto si copiano nella cartella dei PDF se mancano, controllando lo sha256;
  un PDF diverso da quello locale lascia quello locale, uno danneggiato si scarta.

### Solo finestra (come Voicebox)
- Iudex si usa dalla sua finestra: pagine, API e PDF rispondono solo con il token del file
  `token` nella cartella dei dati (creato al primo avvio, rigenerabile con
  `POST /api/token/rigenera`). La finestra entra da `/accesso?codice=...`, che lascia un
  cookie di sessione HttpOnly e SameSite=Strict; il server MCP manda il token nell'header
  `X-Iudex-Token` (riletto dal file a ogni chiamata, oppure `IUDEX_TOKEN`). Un browser che
  apre l'indirizzo locale vede solo l'invito ad aprire Iudex dalla finestra. `/health` e i
  file statici restano liberi.
- Tolti `--apri` e `scripts/avvia.cmd` (la modalità browser): `python -m iudex` resta come
  backend senza finestra per chi integra Iudex; la finestra è `python -m iudex.desktop`.

### Installazione
- Installer per Windows: nuova pagina "Cartella dei PDF" (scritta in
  `%APPDATA%\Iudex\installazione.ini`, letta al primo avvio) e avviso se manca WebView2
  (Windows 10).
- AppImage per Linux: la finestra pywebview con GTK e WebKitGTK del sistema al posto del
  browser; se WebKitGTK manca, un messaggio con il comando per installarlo.
- Senza installer (Linux, sorgenti) la finestra chiede al primo avvio dove conservare i PDF.
- Su Linux Iudex spegne il renderer DMABUF di WebKitGTK (`WEBKIT_DISABLE_DMABUF_RENDERER=1`,
  se non è già impostata): senza accelerazione grafica la finestra restava bianca.
- Workflow di rilascio: PyGObject sotto la 3.51 e i typelib GIRepository e AyatanaAppIndicator
  per la build Linux (con PyGObject recente l'hook di PyInstaller non trova GIRepository 2.0).
- La finestra usa l'icona di Iudex (la stessa dei collegamenti) anche avviata dai sorgenti:
  prima mostrava l'icona di serie di Windows (quella di `pythonw.exe`). Su Windows pywebview
  riceve il `.ico`, su Linux il PNG. Vale anche per le altre app che usano la stessa finestra.
- Lista delle prove degli installer su macchina virtuale: `docs/prova-installazione.md`.

### App autonoma
- `Guscio(nascosto=True)`: la finestra parte nascosta, solo come icona nell'area di notifica
  (avvio con il sistema, per le altre app).

### Correzioni
- L'eseguibile senza console si fermava all'avvio del server ("Unable to configure formatter
  'default'": uvicorn chiama `sys.stdout.isatty()` e senza console `sys.stdout` è `None`):
  stdout e stderr vanno su `os.devnull`, i log restano nel file.

## 0.7.0 — 2026-10-26

### App autonoma
- Installer per Windows (PyInstaller in una cartella + Inno Setup: per l'utente, senza
  amministratore, collegamenti, disinstallazione che lascia i dati) e AppImage per Linux
  (server e browser predefinito); workflow `Rilascio` sui soli tag `v*` che costruisce i
  pacchetti, calcola gli sha256 e pubblica `latest.json` nella release.
- Pacchetto `iudex/autonoma/`, riusabile anche da altre app: cartella dei dati per sistema quando
  Iudex gira da un eseguibile (`%APPDATA%\Iudex`, `~/Library/Application Support/Iudex`,
  `~/.local/share/iudex`; dai sorgenti resta `dati/`), con le sottocartelle `backup/` e
  `log/`; `GET /health` riconoscibile (`{"app": "iudex", "versione", "pid"}`); scelta della
  porta (riuso dell'istanza già accesa, altrimenti la prima porta libera); sorveglianza del
  processo genitore; log su file con rotazione.
- `python -m iudex` accetta `--data-dir`, `--port` e `--parent-pid` (backend di un'app, come
  in Voicebox).
- Copia di sicurezza settimanale del database con `VACUUM INTO` in `backup/` nella cartella dei
  dati (le ultime otto), all'avvio.
- Aggiornamenti dell'app installata: all'avvio Iudex legge `latest.json` della release più
  recente su GitHub e, se c'è una versione nuova, lo dice nella scheda Stato e nel piè di
  pagina; "Scarica e installa" prende l'installer, ne controlla lo sha256 pubblicato in
  `latest.json` e lo avvia. Niente aggiornamenti silenziosi. Dai sorgenti il controllo è
  spento (si aggiorna con git); `IUDEX_AGGIORNAMENTI=0` lo spegne anche nell'app installata.
- La finestra nativa (`python -m iudex.desktop`) ha un'icona nell'area di notifica con Apri,
  Mantieni in esecuzione ed Esci; l'extra `desktop` aggiunge `pystray` e `pillow`.

### Rete
- **Impronta browser del giorno**: Iudex dichiara gli header (User-Agent, Accept-Language,
  client hints, Accept della pagina) di un browser installato su Windows, Chrome 155, Edge
  157 o Firefox 158, scelto dalla data del calendario: lo stesso per tutta la giornata anche
  riavviando, un altro a mezzanotte, quando la sessione (cookie) si riapre. `IUDEX_IMPRONTA`
  (`chrome`, `edge`, `firefox`) ne fissa uno; la scheda Stato e `/api/stato` mostrano quello
  in uso. I `sec-ch-ua` di Chromium si calcolano dalla versione con l'algoritmo del browser
  (`iudex/impronte.py`). Cambiano solo gli header: l'impronta TLS resta quella di Python.

### Manutenzione
- Versioni minime delle dipendenze alzate: `fastapi` ≥0.157, `uvicorn[standard]` ≥0.54,
  `httpx` ≥0.28.1, `mcp` ≥2.3, `pywebview` ≥6.2.1, `setuptools` ≥84.2.1; nella CI `actions/checkout` e `actions/setup-python` v7.
- La versione del pacchetto si legge da `iudex/__init__.py`: `pyproject.toml` diceva
  ancora 0.4.0.
- Dependabot raggruppa gli aggiornamenti: una PR al mese per pip e una per le Actions.

## 0.6.0 — 2026-10-22

### Ricerca
- **Segnali di orientamento**: in cima ai filtri, quanti provvedimenti fra i risultati
  dichiarano un contrasto («contrasto giurisprudenziale», «difforme orientamento») o
  richiamano un orientamento consolidato («orientamento consolidato», «in senso conforme»).
  I conteggi sono `facet.query` nella stessa richiesta della ricerca; la spunta filtra e
  evidenzia le frasi. Senza spunta i risultati restano quelli del sito. Idea ed elenco delle
  frasi da mcp-legal-it (capazme, Apache-2.0).

### Esportazione
- **FollowTheMoney**: le sentenze consultate come entità `.ftm` (CourtCase, Document,
  Person, CourtCaseParty), per `ftm` e Aleph; validato con followthemoney 4.11.1.

### Server MCP
- Errori come `ToolError` (il modello legge il messaggio), annotazioni di sola lettura,
  parametri con valori ammessi nello schema, filtro `segnale` e conteggi dei segnali.
- `leggi_sentenza` alla prima lettura di un testo lungo restituisce l'inizio e la parte
  dal P.Q.M., con i caratteri omessi indicati. Richiede `mcp` 2.x.
- Test in memoria con `Client(mcp)`; la CI installa l'extra `mcp`.

### Robustezza
- Dopo un 403 o un 429 Iudex non manda richieste per il tempo di `Retry-After` (secondi o
  data HTTP; un minuto se manca, al più un'ora) e lo mostra nella scheda Stato; il 403 e
  una pagina HTML al posto del JSON fanno riaprire la sessione.
- Risposte del server senza l'elenco dei documenti e risposte HTML del servizio dei
  riferimenti normativi sono errori espliciti e non finiscono in cache.
- Errori imprevisti in JSON («errore interno di Iudex»), dati non validi con 422 e campo;
  corpi di POST e PUT validati con Pydantic.
- Voci di cache scadute tolte all'avvio (indici su `quando`), seguite da `VACUUM` così
  il file si riduce e i dati cancellati non restano recuperabili.
- `python -m iudex --apri` apre il browser quando il server risponde, sulla porta di
  `IUDEX_PORTA`; se Iudex è già avviato apre quello. `avvia.cmd` lo usa.

### Documentazione
- Revisione terminologica dei testi; guida, domande frequenti e README aggiornati;
  anteprima social `docs/immagini/anteprima-social.png`.

## 0.5.0 — 2026-10-21

### Diario delle consultazioni
- Scheda **Diario**: archivio personale permanente, per giorno, delle ricerche fatte
  (parole, filtri, risultati, pagina) e delle sentenze aperte da ciascuna. La stessa
  sentenza aperta in giorni diversi da ricerche diverse compare sotto ognuna (tabella
  `diario`, una riga per azione).
- Delle sentenze aperte Iudex conserva la **risposta intera del server**, testo compreso,
  una volta sola per sentenza (tabella `consultate`, JSON compresso con zlib); dei risultati
  non aperti solo il conteggio. Una sentenza già in cache ma mai consultata viene richiesta
  una volta per acquisire la risposta JSON integrale. Nessun pulsante della cache tocca le due tabelle.
- Nel pannello di lettura: «Aperta *N* volte», prima apertura e ricerche di provenienza
  cliccabili (`/api/sentenza/{id}?da=<permalink>`).
- API: `GET /api/diario` (per giorno o per sentenza), `GET /api/diario/giorni`,
  `GET /api/consultate`, `GET /api/consultate/{id}/grezzo`, `GET /api/export/diario`
  (JSONL, CSV), `GET /api/export/consultate` (zip con `<id>.json` e `<id>.txt`),
  `POST /api/backup` (`VACUUM INTO dati/iudex-AAAAMMGG-HHMMSS.sqlite`).
- Guida, domande frequenti e README aggiornati; i testi conservati contengono dati
  personali in chiaro e restano solo in `dati/`.

### Correzioni
- `query.py`: parentesi attorno alle due clausole `tipoprov` delle ordinanze; senza,
  `ord. 5/2023` restituiva tutte le ordinanze interlocutorie (in Solr `AND` lega più forte
  di `OR`).
- Nessun collegamento al PDF per i provvedimenti «in fase di oscuramento», come sul sito.
- `client.py`: il `GET` iniziale della pagina avviene dentro il lock (`_invia` +
  `_richiesta`); `app.py`: controllo dell'header `Host` contro il DNS rebinding, lista
  delle sigle in memoria; `mcp_server.py`: host e porta dalle impostazioni.

## 0.4.0 — 2026-10-21

### Interfaccia
- Il menu **Informazioni** si chiama **Help** e contiene due pagine nuove: la **Guida
  all'utilizzo** (flusso di lavoro e funzione di ogni voce) e la **Licenza** (MIT, testi
  della Corte, componenti di terzi).
- **Logo** nella barra di navigazione, a sinistra del nome, con variante per il tema scuro.
- Il piè di pagina mostra solo la versione; il conteggio delle richieste e della cache
  resta nella scheda Stato.

### Repository
- Riordino secondo le convenzioni di GitHub: avviatori in `scripts/`, logo originale e
  script di generazione in `assets/logo/`, `CONTRIBUTING.md`, `SECURITY.md`,
  `.editorconfig`, `.gitattributes`, integrazione continua (ruff + pytest su Python 3.11 e
  3.13), Dependabot mensile e modelli per segnalazioni e pull request in `.github/`.
- `docs/analisi-sito.md`: sezione sulle chiamate e pagine del sito che Iudex non usa
  (permalink `detail.html`, telemetria `app.document`, requisitoria, precedenti collegati,
  liste dei filtri con `facet.prefix`, suggerimenti con `kind:"key"`, provvedimenti in
  fase di oscuramento).

### Ricerca
- Costruttore delle query riscritto **dalla specifica della sintassi** (`docs/analisi-sito.md`),
  senza codice derivato dal JavaScript del sito (che è GPL-3). Stesse clausole del sito e tre
  miglioramenti: `NOT parola` e `-parola` **escludono davvero** (sul sito finivano dentro una
  frase); i caratteri speciali sono protetti anche con gli operatori (`a:b OR c`); gli
  estremi accettano `Cass. civ.` davanti, il tipo in fondo (`n. 99 del 2025 sent.`) e il
  trattino (`123-2024`).

## 0.3.1 — 2026-10-21

### Grafica
- **Logo** di Iudex (bilancia con corona d'alloro e circuiti) nel README, con sfondo
  trasparente e variante per il tema scuro di GitHub.
- **Favicon** ricavata dal logo: tratti bianchi su quadrato blu, leggibile anche a 16 px,
  al posto della "I" provvisoria.
- La voce Informazioni della barra ha la stessa grandezza delle altre voci (era rimasta
  più piccola).
- Schermate del README rifatte con la barra attuale (icone sole e luna).
- Tolto l'avviso sul Garante dalla pagina iniziale; la risposta sui dati personali resta
  nelle domande frequenti.

## 0.3.0 — 2026-10-21

### Grafica
- Interfaccia allineata a **Exploratores**: stesse variabili di colore (`#0066ff`, `#333`,
  `#888`, `#f9f9f9`), font Inter ospitato in locale, barra di navigazione fissa con
  sottomenu, riquadro di ricerca, pulsanti bianchi con passaggio in blu, tabelle con righe
  alternate, piè di pagina fisso. Sparisce il carattere Palatino e la palette porpora.
- **Tema scuro** con scelta **automatica in base all'orario**: per impostazione predefinita
  scuro dalle 19 alle 7 (ora del computer), orari modificabili nella scheda Stato; il
  tema si sceglie con le icone sole e luna nella barra; un secondo clic su quella attiva
  torna all'automatico.
- Le voci Cronologia, Ricerche salvate, Preferiti e Stato stanno nella barra di navigazione;
  le pagine informative sono nel sottomenu Informazioni. Indirizzi `#cronologia`,
  `#salvate`, `#preferiti`, `#stato` per aprire direttamente una scheda.

## 0.2.0 — 2026-10-21

### Novità
- Filtro per **materia** (classificazione del CED), nella stessa risposta della ricerca.
- Pannello di lettura: testo in **paragrafi**, salto al **P.Q.M.**, carattere regolabile,
  evidenziazione calcolata dal server anche per frasi, troncamenti e riferimenti normativi.
- **Riferimenti normativi** del provvedimento leggibili e cliccabili (ricerca per norma).
- **Colonne ridimensionabili** trascinando le maniglie: pannelli dei filtri e del testo,
  tabelle di cronologia, ricerche salvate e preferiti; larghezze conservate nel browser,
  doppio clic per ripristinare, frecce da tastiera.
- Cronologia, ricerche salvate e preferiti in tabelle; **note** sui preferiti; eliminazione
  delle singole voci di cronologia.
- **Controllo delle novità** delle ricerche salvate, su richiesta (una chiamata per ricerca).
- **Esportazione** fino ai primi 100 risultati (al più due richieste).
- Barre proporzionali nei filtri; scorciatoie `j`/`k`, `Invio`, `Alt+→`/`Alt+←`.
- Pulsanti per svuotare la cache; percorso dell'archivio nella scheda Stato.
- Pagine informative: domande frequenti, versioni, software simili (anche in `docs/`).
- **Finestra nativa** (`avvia-finestra.cmd`, extra `desktop`, pywebview).
- **Server MCP** (`python -m iudex.mcp_server`, extra `mcp`) per assistenti e LLM locali.

### Sicurezza
- Le API rispondono solo all'interfaccia di Iudex (header `X-Iudex`): una pagina di un
  altro sito non può usare Iudex per interrogare la Corte.

### Correzioni
- Il piè di pagina non si sovrappone più all'elenco dei risultati.
- La navigazione fra le occorrenze scorre solo il pannello del testo.

## 0.1.0 — 2026-10-21

Prima versione.

- Ricerca su SentenzeWeb per parole, estremi e riferimento normativo con la stessa sintassi
  del sito ufficiale; filtri per archivio, tipo, sezione, anno e sottosezione.
- Una sola richiesta al server per ricerca (conteggi dei filtri inclusi), intervallo minimo
  di 2 secondi, nessun suggerimento inviato al server, un solo nuovo tentativo.
- Pannello di lettura con testo integrale, occorrenze evidenziate e navigabili, massima,
  riferimenti normativi indicizzati, collegamento al PDF ufficiale, citazione da copiare.
- Cronologia, ricerche salvate, preferiti, indirizzi ricaricabili.
- Esportazione CSV, JSON e Markdown; cache locale SQLite dei testi aperti.
- Documentazione dell'analisi del sito in `docs/analisi-sito.md`.
