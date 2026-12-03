# Landing FANUC CRX — Richiesta materiali (versione wireframe)

> Data: 2 dicembre 2026
> Riferimento: wireframe `wireframe-conversione`, commit `143610d` — https://estro2026.github.io/Fanuc-landing/wireframe/
> Progetto: landing page italiana robot collaborativi FANUC CRX per PMI. Obiettivo: far conoscere il prodotto e raccogliere lead.
> Sostituisce la richiesta del 17 novembre 2026, scritta per il mockup (video hero, pannello giallo, 8 video, testimonianza).

La struttura è definita e il copy è una proposta da approvare. Per passare allo sviluppo in Drupal e poi pubblicare servono i materiali qui sotto, divisi per priorità. Le specifiche tecniche sono **PROPOSTA** nostra, ricavate dalle misure del wireframe: se i vostri standard sono diversi, ci adeguiamo.

**Legenda priorità**
- **A — Bloccante:** senza questo la landing non può andare online.
- **B — Qualità:** la landing può uscire anche senza, ma resta con materiale provvisorio o con una sezione in meno.
- **C — Arricchimento:** migliora la pagina, non è indispensabile.

**Formati immagini (valido per tutti i punti sotto):** JPG o WebP, sRGB, peso massimo 250 KB ciascuna dopo l'ottimizzazione. Le dimensioni indicate sono quelle minime per schermi ad alta densità (2×). Niente scritte, loghi o sovrimpressioni dentro le immagini: il testo è già nella pagina. Per ogni immagine ci serve il **testo alternativo** in italiano, oppure ce lo scriviamo noi e voi lo approvate.

---

## 1. Immagine della hero — priorità A

Nella hero non c'è più il video: testo a sinistra, **una immagine fissa** a destra, alla stessa altezza del testo. Oggi c'è un segnaposto.

- [ ] **Soggetto:** robot CRX al lavoro accanto a un operatore, in un ambiente realistico da PMI italiana (officina, linea di produzione, magazzino). No studio con fondo neutro, no stock generico.
- [ ] **Formato 3:2**, minimo **2000 × 1334 px**. Su desktop viene mostrata a 713 × 476 px, su smartphone a tutta larghezza (375 × 246 px).
- [ ] **Soggetti al centro dell'inquadratura**, tra il 15% e l'85% dell'altezza: l'immagine viene ritagliata in modo diverso a seconda dello schermo e dello zoom del browser.
- [ ] Colori dell'ambiente neutri: il giallo FANUC presente in scena è benvenuto.

---

## 2. Video di presentazione della serie CRX — priorità B

Sotto la hero, nella sezione dei problemi delle PMI, c'è un riquadro 16:9 con pulsante play (componente "Ti presentiamo la serie CRX" di fanuc.eu). Su fanuc.eu esiste già un video promozionale CRX.

Due strade, da scegliere:
- [ ] **Usare il video promozionale già pubblicato su fanuc.eu:** ci serve l'autorizzazione e il file originale.
- [ ] **Un video dedicato**, con le specifiche sotto.

**Specifiche**
- [ ] Formato **16:9**, minimo 1920 × 1080 px, durata consigliata 30–60 secondi.
- [ ] Parte **solo al clic** sul play: l'audio è ammesso. In questo caso servono i **sottotitoli in italiano** (file `.vtt`).
- [ ] Consegna in **MP4 (H.264)** e **WebM (VP9)**, peso massimo 8 MB ciascuno, 25 fps.
- [ ] Un **fotogramma fisso (poster)** da 1186 × 666 px, mostrato prima del play.
- [ ] Se il video è ospitato su una piattaforma (YouTube, Vimeo, CANTO), il link e le impostazioni di privacy/cookie dell'incorporamento.

---

## 3. Immagini degli 8 benefit — priorità B

Il carosello "Non tutti i cobot sono uguali: 8 motivi per scegliere CRX" ha 8 card, ognuna con una **immagine quadrata 172 × 172 px** (minimo **344 × 344 px**, formato 1:1). Non sono più previsti video.

| # | Benefit | Soggetto richiesto |
|---|---|---|
| 1 | Fino a 30 kg | CRX-30iA che movimenta un carico pesante |
| 2 | 8 anni senza manutenzione | CRX in una linea produttiva reale, ciclo continuo |
| 3 | Ripetibilità ±0,03 mm | Presa e posizionamento di precisione |
| 4 | Versioni per alimenti | Modello CRX Food in ambiente alimentare |
| 5 | Sensori di forza di serie | Operatore che guida a mano il robot, o contatto e arresto |
| 6 | Setup rapido 200-240 V | Installazione con controllore compatto |
| 7 | Programmazione drag & drop | Tablet teach pendant in uso, con schermo FANUC autentico |
| 8 | EOAT facili da collegare | Pinza o accessorio approvato FANUC (ad esempio Schmalz) collegato al robot |

- [ ] **Soggetto al centro** del quadrato, margini liberi sui lati.
- [ ] In alternativa alle foto, i **pittogrammi ufficiali FANUC** (come nel componente "Vantaggi per la tua azienda" di serie-crx), in SVG: ditelo e li usiamo al posto delle foto.

---

## 4. Immagini delle 6 applicazioni — priorità B

La griglia "Cobot per handling, saldatura e pallettizzazione" ha 6 tessere gialle con una miniatura per settore: **120 × 80 px, formato 3:2**, minimo **240 × 160 px**.

Settori (da fanuc.eu/it-it/serie-crx): **Metalmeccanica · Food & Beverage · Logistica e packaging · Elettronica · Automotive · Medicale.**

- [ ] Una miniatura per settore, con il **robot e il contesto riconoscibili anche a dimensione ridotta** (inquadratura stretta, niente panoramiche).
- [ ] Se esistono foto di applicazioni reali, sono preferibili a quelle di solo prodotto.
- [ ] Conferma o modifica dell'elenco dei 6 settori.

---

## 5. Immagine del banner Iperammortamento — priorità B

Nella sezione "Iperammortamento 2026: CRX può rientrarci" il banner è **a tutta larghezza** (come sulla home di fanuc.eu): immagine di sfondo e, sulla metà destra, un pannello scuro **semitrasparente (opacity 0,8)** attraverso cui l'immagine si intravede.

- [ ] **Soggetto:** CRX in una linea di produzione interconnessa o con dati a schermo (tema "digitale / industria 4.0"), pulito e poco affollato.
- [ ] **Formato 3:2**, minimo **2850 × 1920 px** (su desktop il banner è 1425 × 960 px, a tutta larghezza).
- [ ] **Soggetto principale nella metà sinistra**, perché la destra è coperta dal pannello. Su tablet e smartphone l'immagine è mostrata da sola, a tutta larghezza (360 px di altezza, 246 px su smartphone): il soggetto deve restare visibile anche nel ritaglio centrale.
- [ ] La metà destra può essere più neutra: sotto il pannello il dettaglio si attenua.

---

## 6. Loghi clienti — priorità B

Sotto il blocco "Affidabilità FANUC, assistenza in Italia" c'è una riga di **5 loghi cliente**, ognuno in un riquadro 224 × 80 px.

- [ ] **Elenco dei clienti** da mostrare (massimo 5).
- [ ] **Autorizzazione scritta** di ciascun cliente a usare il proprio logo su questa landing (senza, non possiamo pubblicarli).
- [ ] Loghi in **SVG** a colori, oppure in versione monocromatica se preferite uniformarli. Se non arrivano, la riga viene tolta e la sezione resta come blocco centrato con titolo e testo.

La testimonianza di Bonvicini Carpenteria **non è più in pagina** in questa versione (vedi "Non più necessari").

---

## 7. Palette e font — priorità A

Il wireframe è in scala di grigi di proposito. Per passare ai colori reali:

- [ ] **Palette definitiva:** la landing eredita i colori del tema Drupal di fanuc.eu (giallo rilevato `#FED100`, blu scuro `#06161F`, bianco) oppure segue il Brand Platform (`#FFD702`, `#C32C30`, `#000000`)? Serve una scelta unica.
- [ ] **Font:** su fanuc.eu si usa **DIN Pro**. Confermate che il tema Drupal della landing lo carica già e che la licenza copre il dominio di pubblicazione. In caso contrario: DIN Pro Regular, Medium e Bold in WOFF2.
- [ ] **Logo FANUC:** confermare che il file SVG in uso (rosso `#C32C30`) è quello ufficiale, oppure inviare quello corretto.
- [ ] **Icone social del footer:** nel wireframe i tre cerchi da 30 px contengono le lettere F, Y, L. Servono le icone **Facebook, YouTube e LinkedIn** in SVG, come su fanuc.eu, e conferma dei tre profili collegati (FanucEurope, @FANUCEurope, fanuc-europe).

---

## 8. Approvazione copy e contenuti — priorità A

Il copy di tutte le sezioni è una **PROPOSTA** diretta e senza fronzoli, con le keyword della campagna Google Ads (nov 2026 – mar 2027). Da approvare per iscritto. I punti sensibili:

- [ ] **Hero:** titolo "Robot collaborativi CRX: il primo robot per la tua PMI" e CTA "Parla con un esperto".
- [ ] **Assistenza in Italia:** la frase "supporto e assistenza FANUC in Italia, dalla scelta del modello all'avvio" viene dagli annunci. Ci servono i **dettagli da poter dichiarare** (sedi, tecnici, ricambi) oppure l'indicazione di lasciare il claim generico.
- [ ] **Formazione CRX gratuita:** confermare che l'e-learning su crx.fanuc.eu è gratuito e accessibile a tutti.
- [ ] **FAQ:** le 7 domande e risposte (programmazione, piccoli lotti, modello adatto, protezioni, tempi di installazione, costo, iperammortamento) sono volutamente prudenti: nessun prezzo o tempo promesso.
- [ ] **Annunci:** conferma di quali gruppi di annunci (Cobot CRX, Robotica per PMI, Pallettizzazione, Automazione macchine utensili, Brand · Robotica) puntano a questa landing. I volumi e le keyword sono in `keyword-landing-crx.md`.

---

## 9. Aspetti legali — priorità A

- [ ] **Privacy e cookie:** footer e form rimandano all'informativa di fanuc.eu. Serve conferma che copra anche i dati raccolti dal form (nome, cognome, e-mail, paese, telefono, azienda, titolo, interesse) o un'informativa dedicata.
- [ ] **Consenso marketing:** conferma del testo della casella ("Sono interessato a ricevere aggiornamenti da FANUC sull'automazione di fabbrica. Autorizzo FANUC a inviarmi e-mail pertinenti al mio interesse.").
- [ ] **Banner cookie:** quale strumento di consenso usare (lo stesso di fanuc.eu?) e con quale configurazione.
- [ ] **Iperammortamento:** il testo è solo descrittivo, senza aliquote. Va verificato da un **consulente fiscale** con il riferimento normativo aggiornato (Legge 30/12/2025 n. 199, art. 1, commi 427–436, e atti attuativi). Conferma che l'affermazione "i robot collaborativi sono tra i prodotti FANUC indicati per l'incentivo" è corretta.
- [ ] **Conferma dei dati tecnici** usati in pagina (fonte: fanuc.eu/it-it/serie-crx):
  - sei modelli CRX da 3 a 30 kg, sbraccio fino a 1.756 mm;
  - **8 anni senza manutenzione**, con le **condizioni da riportare nella nota con l'asterisco** (oggi su fanuc.eu non sono indicate);
  - ripetibilità fino a ±0,03 mm, a seconda del modello;
  - versioni Food con lubrificante NSF-H1 idoneo al contatto alimentare;
  - sensori di forza interni di serie, senza hardware o software aggiuntivi;
  - controllore 200–240 V su alimentazione standard, senza superfici speciali;
  - affidabilità verificata con test di vita accelerati.

---

## 10. Aspetti tecnici (Drupal) — priorità A

- [ ] **Componenti Drupal disponibili:** conferma che nel tema sono già presenti, e riutilizzabili, i componenti su cui è costruito il wireframe: hero testo + immagine, barra ancore sticky, media + testo, carosello "Vantaggi per la tua azienda", griglia a tessere, banner "Dispositivi CRX", blocco centrato, FAQ, form "Contattaci", header e footer. In caso contrario, indicare quali vanno sviluppati.
- [ ] **Destinazione del form:** CRM o sistema a cui inviare le richieste, ed eventuale indirizzo e-mail di notifica. Campi: Nome, Cognome, E-mail, Paese, Telefono, Seleziona la tua richiesta, Azienda, Titolo, Specificare il proprio interesse, consensi.
- [ ] **Voci del menu "Seleziona la tua richiesta":** oggi proposte *Valutare CRX per la mia produzione · Richiedere un preventivo · Iperammortamento 2026 · Vedere una demo*. Da confermare o sostituire con quelle usate dal CRM.
- [ ] **Dominio, percorso e hosting:** URL della landing sull'istanza Drupal di fanuc.eu (o sottodominio) e chi la pubblica.
- [ ] **Misurazione:** ID di Google Tag Manager / GA4, **tag di conversione Google Ads** per l'invio del form, eventi da tracciare (invio form, clic su "Parla con un esperto" e "Scopri se la tua azienda può accedere", avanzamento del carosello).
- [ ] **Link legali del footer:** confermare che i link a fanuc.eu (condizioni di utilizzo, privacy, termini, segnalazione conformità, note legali) sono quelli da usare. Si aprono in una nuova scheda.

---

## Non più necessari in questa versione

Richiesti nella versione del 17 novembre per il mockup e **ora tolti**:

- Video di sfondo della hero (loop 8–15 s, MP4/WebM, soggetti a destra).
- 8 video 4:3 per le card "Vantaggi", con relativi poster.
- Testimonianza **Bonvicini Carpenteria** (foto, liberatoria, citazione): non è in pagina. Se verrà reinserita, serviranno di nuovo la conferma sulla liberatoria e la foto originale.
- Font **Druk Medium** e tagline **"Automation has a name."** in versione negativa: erano del mockup di brand, non servono al wireframe.
- Autorizzazione ai file CANTO usati come immagini provvisorie nel mockup: nel wireframe ci sono solo segnaposto, nessun asset FANUC caricato da server esterni.

---

### Come inviare i materiali

Immagini, video e font tramite link di download (WeTransfer, cartella condivisa o CANTO). Liberatorie e documenti legali in PDF. Per qualsiasi dubbio sulle specifiche possiamo fissare una breve call.
