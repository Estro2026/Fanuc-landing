# Istruzioni Sara

## 2026-11-17 — Look & Feel (Brand Platform, slide "Look & Feel")
- Fase: mockup / implementazione landing
- Testo: "da questa slide estrapola il look and feel che deve trasparire nella landing attraverso anche elementi grafici e ui"
- Fonte: MATERIALE (Brand Platform) → proposte = PROPOSTA, WAITING_FOR_APPROVAL
- Agenti coinvolti: ui-art-direction, accessibility (contrasti su giallo), image-curator (cutout prodotto)
- APPROVATO (2026-11-17): proposte 1–4 — hero sfumato giallo→giallo 20%, logo a linguetta in alto a destra, parola-chiave rossa (`.h-accent`), barra CTA rossa dal bordo sinistro (`CtaBand.vue`, prima delle FAQ)
- In attesa di asset CANTO: proposte 5–8 (vedi sotto per elenco aggiornato)

## 2026-11-17 — Look & Feel parte 2 (slide Brochure, Editorial/Handbook, Inside FANUC Magazine)
- Testo: "anche qui hai altre slide che comunicano il look and feel"
- Fonte: MATERIALE → proposte A–G = PROPOSTA, WAITING_FOR_APPROVAL
- Agenti coinvolti: ui-art-direction, content-language (titoli bicolore), image-curator (callout, foto)
- Proposte precedenti 5–8 restano valide
- APPROVATO (2026-11-17, "applica quello che puoi, l'importante che non rompi le regole"): A–D
  - A: H2 bicolore con `.h-accent` su tutte le sezioni (solo colore, testo invariato)
  - B: numeri trust strip hero in Druk 32–44px con separatori verticali
  - C: `.eyebrow--band` (fascia grigio scuro, testo bianco) su Vantaggi e Incentivi
  - D: Perché FANUC su fondo nero con accenti gialli
  - Contrasti misurati: accenti rossi 3.7–5.6:1 (solo testo ≥32px), testi piccoli ≥12:1
- In attesa di asset: E, F, G

## 2026-11-17 — Regole: niente gradienti, contrasto CTA
- Testo: "tra le regole è esplicito di non usare i gradienti / attenzione ai contrasti delle cta in stato di default e in hover rispetto allo sfondo / le regole devono rimanere la tua guida fondamentale e cerca di rendere la landing all'avanguardia, estetico"
- Fonte: CLIENTE (Sara) — APPROVATO come regola permanente
- Applicato: gradiente hero rimosso (revoca proposta 1); CTA per superficie con token in layout.css
  - chiaro: nero/giallo → hover rosso/bianco · `.surface-yellow`: rosso/bianco → hover nero/giallo · `.surface-dark`: giallo/nero → hover bianco/nero
  - focus ring per superficie; form disabilitato senza opacity
  - Contrasti misurati: testo ≥5.6:1, bordo CTA vs sfondo ≥4:1 in ogni stato
- Agenti: accessibility, ui-art-direction

## 2026-11-17 — Avanguardia nel rispetto delle regole (proposte 1–6)
- Testo: "Tutte 1-6" — APPROVATO
- 1 Transizione Smart Square tra sezioni: `.section-cut` + `--cut-prev` (layout.css), triangolo 45° col colore della sezione precedente, spacing invariato
- 2 Hero da poster: H1 a tutta larghezza (48–140px), sotto testo/CTA e immagine; nessuna sovrapposizione immagine-testo per non perdere leggibilità
- 3 Indice numerato: `.eyebrow--indexed` con contatore CSS 01–07 (typography.css)
- 4 Microinterazioni: `--cut` registrata con @property; hover CTA allarga il taglio; card con rivelazione diagonale a 45° (`.reveal-cut`, src/composables/revealCut.ts), 400ms, disattivata con prefers-reduced-motion. Hover-ingrandimento solo su elementi cliccabili
- 5 Smart Grid visibile: `.smart-grid-bg` su Vantaggi (linee gialle su giallo 20%) e Incentivi (linee bianche su giallo), 1px, SVG pieno
- 6 Barra avanzamento gialla 2px nell'header (sostituisce il bordo allo scroll)
- Fix collaterale: rimosso id="faq" duplicato
- Agenti: ui-art-direction, motion, accessibility

## 2026-11-17 — Footer, colori, cliché, hero video
- Testo: link privacy/cookie e footer dal sito fanuc.eu/it-it/serie-crx, social con loghi, footer più compatto, niente opacity, togliere cliché AI, hero più d'impatto con il robot — APPROVATO ("Sì, procedi")
- Footer: 6 link legali ufficiali, social Facebook/YouTube/LinkedIn (icone in cerchio come fanuc.eu), assistenza → /it-it/lattenzione-al-cliente-attraverso-servizi-sostenibili, layout a 3 righe (~300px). Link privacy del form → informativa ufficiale
- Taglio 45°: triangolo sborda 1px per coprire la riga sub-pixel; rimosso dalla prima sezione dopo l'hero (sotto c'è il video)
- Colori: testi grigi su giallo → nero pieno; errore form `#ff6b6b` → etichetta rosso FANUC/bianco; rimossi token non ufficiali `--fanuc-white-80/60`. Logo SVG usa #c32d30 (file cliente, non modificato)
- Cliché rimossi: icone finte con simboli Unicode (slot vuoti per pittogrammi CANTO), frecce → nei link di testo (sostituite da sottolineatura); freccia mantenuta solo nella barra CTA (pubblicità FANUC)
- Hero: video CRX dal DAM CANTO in hotlink TEMPORANEO, muted/loop, tasto pausa, fermo con prefers-reduced-motion; box giallo Smart Square sovrapposto. Prima del go-live: loop breve approvato e ospitato con la landing
- Agenti: ui-art-direction, accessibility, ai-cliche-generic-style

## 2026-11-17 — Correzioni: accenti titolo, tinte come sfondo, menu footer
- Testo: titolo hero sovrapposto all'eyebrow; sfondo Vantaggi "con opacity"; menu ripetuto nel footer "non va bene" — CLIENTE
- Titoli h1/h2: padding-top 0.14em per le maiuscole accentate (regola condivisa)
- Regola: niente tinte gialle come sfondo di sezione o box (sembrano trasparenze) → Vantaggi e box testimonianza in giallo pieno
- Footer: rimosso il menu di navigazione (duplicava l'header)

## 2026-11-17 — Hero nella viewport + percepito
- Testo: "la hero compreso il pulsante pause deve essere visibile nella viewport ... fai uno sforzo in più per aumentare ancora di più il percepito" — CLIENTE/APPROVATO
- Hero alta esattamente 100svh − header; titolo scala anche con l'altezza; dati in fascia nera con numeri gialli; pausa in alto a destra. Verificato a 1280×720, 1366×768, 1440×900
- Asset CANTO ufficiali (da fanuc.eu/it-it/serie-crx) centralizzati in src/data/cantoAssets.ts, hotlink TEMPORANEO:
  - foto applicazioni: cobot su macchina utensile (Metalmeccanica), CRX-5iA FoodGrade, CRX-20iA/L, operatrice con tablet teach pendant
  - pittogrammi SVG bianchi su nero (classe `.pictogram`, maschera CSS): CRX, Fast, Lightweight (sfide); Proven Technology, Maintenance Health, Manual Guidance (Perché FANUC)
- Ingresso pannello hero con diagonale 45° (400ms); selezione testo nei colori brand
- Restano placeholder: video delle 8 card Vantaggi

## 2026-11-17 — Anteprime card Vantaggi
- Testo: "Sì, usale" (foto prodotto CRX come anteprime delle card Vantaggi) — APPROVATO
- Foto CANTO: 01 CRX-30iA · 02 operatore con CRX · 03 CRX-3iA · 04 CRX-10iA FoodGrade · 05 CRX-5iA · 06 CRX-10iA · 07 operatrice con tablet teach pendant · 08 CRX con presa Schmalz
- Applicazioni "Produzione e assemblaggio" → CRX con iRVision (nessuna foto ripetuta in pagina: 12/12 uniche)
- Rimosso il tasto play finto: si reinserisce con i video (shot richiesti in crxBenefits.videoPlaceholder)
- Numero card su badge nero Smart Square (contrasto indipendente dalla foto)
- 2026-11-17 — APPROVATO: il play nelle card Vantaggi torna solo con gli 8 video dedicati (nessun video condiviso). Shot richiesti in `crxBenefits.videoPlaceholder`
- 2026-11-17 — CLIENTE: "i video non si capiscono che sono video" (card Vantaggi) → segnale play giallo Smart Square al centro della foto, solo visivo (non cliccabile, aria-hidden) finché arrivano i video; card tutte della stessa altezza. Hero: ripristinato il tasto pausa quadrato originale

## 2026-11-17 — Testimonianza da caso di successo fanuc.eu
- Testo: "utilizza direttamente questo [alternativa: caso di successo fanuc.eu con estratto e link]" — APPROVATO
- Inserito in Perché FANUC (al posto del placeholder): Bonvicini Carpenteria S.r.l. (Verona, 15 dipendenti, primo cobot CRX-10iA/L, saldatura ad arco). Citazione testuale di Alessandro Bonvicini, foto CANTO del caso, link alla storia completa
- Fonte: MATERIALE (fanuc.eu/it-it/casi-di-studio/il-cobot-crx-di-fanuc-aumenta-la-flessibilita-della-produzione). Autorizzazione all'uso richiesta in docs/06-handoff/richiesta-materiali.md §3
- Richiesta materiali creata: docs/06-handoff/richiesta-materiali.md (video hero con soggetti a destra e senza scritte, 8 video vantaggi, font, conferme asset, legale, tecnico)

## 2026-11-17 — Decisioni secondo le regole brand
- Testo: "segui esattamente le regole" (su colore logo e testi card 01/03) — CLIENTE
- Logo SVG: fill #c32d30 → #C32C30 (rosso ufficiale Brand Platform); forma invariata
- Tone of Voice (apertura sul beneficio), claim invariati e con le stesse precisazioni:
  - 01: "Movimenta carichi fino a 30 kg con il modello CRX-30iA, e scegli nella gamma il carico utile adatto al tuo processo."
  - 03: "Posiziona i pezzi ciclo dopo ciclo con una ripetibilità fino a ±0,03 mm, a seconda del modello e delle specifiche tecniche."
  - Scartate le proposte precedenti: aggiungevano promesse non verificate ("senza interrompere il flusso di linea", "dove fa differenza") (cutout CRX, datasheet, pictogrammi in cerchio, ritmo sezioni)

## 2026-11-26 · Wireframe conversione (branch `wireframe-conversione`)
- Fase: wireframe alternativo. Fonte: CLIENTE (istruzione Sara). Copy: PROPOSTA.
- Testo: altra versione su branch separato, stesso contenuto, wireframe; struttura semplice come le pagine fanuc.eu ROBOSHOT Plast 2026, Iperammortamento 2026 e Descrizione del prodotto. Niente video in hero. Copy più diretto. Obiettivo: far conoscere il prodotto e raccogliere lead.
- Il mockup su `main` non è toccato.

## 2026-11-26 · Wireframe: header, form e footer come fanuc.eu
- Fonte: CLIENTE (istruzione Sara). Header (fascia gialla, barra bianca, logo rosso, CTA gialla), form (fondo giallo, campi bianchi con etichetta a linguetta, INVIA scuro) e footer (#06161F, menu a 2 colonne, social, link legali) replicati dalle pagine fanuc.eu indicate.


## 2026-11-26 · Wireframe v2: px fanuc.eu, scala di grigi, struttura 7 sezioni
- Fonte: CLIENTE (istruzione Sara). Copy: PROPOSTA, fatti da fanuc.eu/it-it/serie-crx (RICERCA).
- Misure rilevate a 1440px su ROBOSHOT Plast 2026, Iperammortamento 2026, Descrizione del prodotto: margini 120px, contenuto 1185px, fascia 32px + header 120px, logo 251x56, hero 747px (immagine 713x476), moduli distanziati 84px, H1 56/66, H2 42/52, H3 32/40, card 384px (padding 32/20/36, icona 172px), immagini applicazioni 580x386, form 2 colonne 563px con campi 60px, footer padding 60/16. Mobile @375: margini 16px, H1 32/40.
- Header, form e footer in scala di grigi come il resto del wireframe.
- Struttura: 1 Hero · 2 Problema PMI (3 punti) · 3 Otto benefit con mini video · 4 Applicazioni per settore · 5 Iperammortamento · 6 Perché FANUC · 7 FAQ e form breve.
- Da confermare: condizioni claim 8 anni, assistenza in Italia (non presente su serie-crx), aliquote e requisiti iperammortamento, loghi clienti.

## 2026-11-26 · Wireframe: barra ancore al vivo
- Fonte: CLIENTE. Fondo della barra a tutta larghezza; testo (x140) e CTA (fine a x1303) restano nella posizione precedente.


## 2026-11-26 · Wireframe: immagini hero e iperammortamento coerenti
- Fonte: CLIENTE. Stessa regola per entrambe: testo 540px dal margine 120px, immagine 713x476 al vivo a destra, immagine e testo centrati in verticale. Mobile: immagine sopra a tutta larghezza.


## 2026-11-26 · Wireframe: footer senza uscite
- Fonte: CLIENTE. Struttura footer fanuc.eu invariata (colonne, social, link legali). Le colonne puntano alle sezioni della landing; Contattaci porta al form. Pagine legali e social si aprono in una nuova scheda, la landing resta aperta.


## 2026-11-26 · Wireframe: keyword e copy dal file Google Ads
- Fonte: CLIENTE (istruzione Sara) su MATERIALE (file Google Ads nov26-mar27). Copy: PROPOSTA.
- Keyword dei gruppi Cobot CRX, Robotica per PMI, Pallettizzazione, Automazione macchine utensili inserite in title, meta, H1, H2, card applicazioni e FAQ. Spunti dagli annunci per hero, sezione problema, benefit, applicazioni, assistenza in Italia. Link secondario 'Oppure richiedi una demo'.
- Mappatura: docs/02-research/keyword-landing-crx.md


## 2026-11-26 · Wireframe: una sola CTA in hero, menu ancore per mobile
- Fonte: CLIENTE. Tolto 'Oppure richiedi una demo': in hero resta solo 'Parla con un esperto'.
- Menu ancore sotto 1024px: pulsante SEZIONI che apre un pannello a tendina con le voci, CTA Contattaci sempre visibile; si chiude scegliendo una voce. Desktop invariato.


## 2026-11-30 · Wireframe: sezioni con i componenti Drupal di fanuc.eu
- Fonte: CLIENTE (Sara ha indicato un componente Drupal per ogni sezione). Copy: PROPOSTA.
- 1 Hero: invariata (componente ROBOSHOT Plast).
- 2 Problema PMI: componente "Ti presentiamo la serie CRX" (video 16:9 con play a sinistra, testo a destra con 3 punti).
- 3 Benefit: carosello "Vantaggi per la tua azienda" (card 384px, passo 410, media 172px, titolo centrato, frecce). Nello slot media: mini video al posto del pittogramma.
- 4 Applicazioni: griglia a tessere (3 colonne, 112px di altezza, immagine 120x80, gap 32px) con 6 settori da serie-crx. Senza "Vedi tutti" (porterebbe fuori dalla landing).
- 5 Iperammortamento: banner "Dispositivi CRX" (immagine al vivo, pannello scuro a destra, testo 474px, CTA).
- 6 Perché FANUC: blocco centrato "Costruisci il tuo futuro con FANUC" + loghi. Testimonianza Bonvicini tolta.
- 7 Form: componente "Contattaci" completo (Paese, telefono con prefisso, tipo di richiesta, titolo, interesse, campi obbligatori).

## 2026-11-30 · Wireframe: carosello e banner allineati agli standard Drupal
- Fonte: CLIENTE. Il sito sarà sviluppato in Drupal: i componenti seguono quelli di fanuc.eu.
- Carosello benefit: come il carosello Drupal di serie-crx. All'inizio solo freccia "Avanti"; "Precedente" compare dopo aver avanzato; "Avanti" sparisce all'ultima card. Cerchio 40px a cavallo del bordo del contenuto, chevron sottile 20x13, centrato sull'altezza delle card. Sotto, barra a segmenti (attivo 6px, inattivi 2px), 64px dalle card. Su mobile solo swipe e barra.
- Banner iperammortamento: come "Dispositivi CRX" @1440, dentro i margini 1185x893; pannello #06161F (nel wireframe grigio scuro) con opacity 0.8 su un livello separato, testo pieno. Su tablet/mobile, impilato, il pannello è pieno.
- Nota: sul mockup la regola brand vieta l'opacità; qui segue il componente Drupal su indicazione di Sara.

## 2026-11-30 · Wireframe: titoli e testi fino ai margini
- Fonte: CLIENTE. Tolti i limiti di larghezza (820px su H2, intro, blocco centrato, FAQ; 540px in hero; 474px nel banner): titoli e testi occupano tutta la larghezza disponibile fino ai margini della pagina o della propria colonna.


## 2026-11-30 · Wireframe: padding uniforme, opacità visibile, frecce select
- Fonte: CLIENTE. Un solo padding per i contenitori con fondo (--pad-box: 70px desktop, 56px mobile), usato dal pannello iperammortamento e dalla sezione form. Il banner non ha più il formato fisso 1185x893: l'altezza segue il contenuto.
- Segnaposto immagine del banner a croce, esteso sotto il pannello: le diagonali si vedono attraverso l'opacità 0.8.
- Menu a tendina del form: freccia a 24px dal bordo destro.


## 2026-11-30 · Wireframe: tolti i loghi clienti
- Fonte: CLIENTE. Sezione Perché FANUC = solo blocco centrato (titolo, testo, filetto), come il componente Drupal 'Costruisci il tuo futuro con FANUC'. Loghi clienti non più richiesti al cliente per questa versione.


## 2026-11-30 · Wireframe: loghi clienti ripristinati
- Fonte: CLIENTE (Sara annulla la richiesta precedente). Loghi clienti di nuovo sotto il blocco centrato di Perché FANUC; restano da ricevere dal cliente.


## 2026-11-30 · Wireframe: hero per schermi zoomati
- Fonte: CLIENTE. Con lo zoom del browser la hero non stava nella viewport, il titolo andava troppo a capo, testo e immagine non erano allineati.
- Hero: altezza = viewport meno header; H1, lead, spazi e altezza immagine scalano anche sull'altezza dello schermo; immagine e testo centrati tra loro. A 1440x900 i valori restano quelli di fanuc.eu (H1 56, lead 28, immagine 476).
- Schermi bassi (altezza <= 760px, es. zoom 125%+ su laptop): header compatto (fascia 16 + barra 88, logo 188x42), freccia di scorrimento nascosta.
- Verificato: 100% (1440x900, 1920x960), 125% (1152x650), 150% (960x540) dentro la viewport; 175% (823x460) supera di circa 30px solo la nota a piè.

## 2026-12-02 · Wireframe: immagini al posto dei mini video nei benefit
- Fonte: CLIENTE. Nel carosello 'Non tutti i cobot sono uguali' lo slot 172x172 contiene un segnaposto immagine (riquadro con diagonali) invece del mini video. I mini video non sono più previsti in questa sezione del wireframe.


## 2026-12-02 · Documenti allineati al wireframe
- Fonte: CLIENTE (Sara: tutto il materiale deve essere aggiornato a questa versione di wireframe). Copy: PROPOSTA.
- docs/06-handoff/richiesta-materiali.md riscritta: hero con immagine fissa 3:2 (niente video), video di presentazione CRX opzionale con poster e sottotitoli, 8 immagini benefit 172x172, 6 miniature applicazioni 120x80, immagine banner iperammortamento 7:4 con pannello opacity .8, 5 loghi clienti con autorizzazione, palette e font (tema Drupal vs Brand Platform), approvazione copy, legale, tecnico Drupal (componenti, form, CRM, tracking, tag conversione Google Ads). Sezione 'Non più necessari': video hero, 8 video, testimonianza Bonvicini, Druk Medium, tagline, asset CANTO.
- docs/claims-ledger.md riscritto sui testi del wireframe (sezioni, claim, fonti, stato).
- Pacchetto Drupal: FANUC-CRX_landing_Drupal_2026-12-02.zip (HTML, CSS, JS, logo, README, docs).


## 2026-12-02 · Asset manifest, release checklist e visual audit allineati al wireframe
- Fonte: CLIENTE (Sara: 'Sì, aggiornali'). I tre documenti erano del mockup (Druk Medium, Smart Square, 8 video, pittogrammi CANTO). Riscritti sul wireframe.
- visual-audit.md ora contiene misure reali fanuc.eu vs wireframe a 1440px e mobile 375px, con esiti OK / delta voluto / da decidere. Aperti: zoom 175%, CTA header su mobile, colori e font reali, controllo a 1024/1280/320px.
- Trovato nel controllo: le icone social del footer sono lettere F/Y/L segnaposto; aggiunte a richiesta materiali, manifest e checklist.


## 2026-12-02 · Documento delle fonti per sezione
- Fonte: CLIENTE (Sara indica la pagina fanuc.eu di origine di ogni sezione). Header, hero, menu intermedio, footer: fanuc-iper-ammortamento-2026. Problema PMI: prodotto/robot/crx-10ia. 8 motivi: fanuc-iper-ammortamento-2026. Applicazioni: /applicazioni. Iperammortamento: home it-it. Affidabilità: costruisci-il-tuo-futuro-con-fanuc. Parla con un esperto: descrizione-del-prodotto.
- Creato docs/03-design/fonti-sezioni.md dopo aver riaperto e misurato ogni pagina. Emersi 6 punti da decidere: banner iperammortamento (home a tutta larghezza vs dentro i margini), blocco Affidabilità (titolo 56/66, sottotitolo 28/39, filetto 186x1 scuro), posizione CTA header, area di testo form (199 vs 140), indirizzo home con parametri Google Ads, componente FAQ.
- Corrette due righe di visual-audit.md: altezza card (405 vs 406 = OK) e larghezza tessere (differenza = solo barra di scorrimento).
- L'URL della home con gclid non è stato aperto con i parametri (per non generare un clic sulla campagna).


## 2026-12-03 · Wireframe allineato alla fonte (punti 1–4)
- Fonte: CLIENTE (Sara: "allinea questi punti alla fonte"). Copy: invariato.
- 1 Banner iperammortamento: variante della home, a tutta larghezza 1425x960, pannello 713px con opacity .8, testo a 96px dal bordo (padding 70/142/70/96). Sotto 1200px padding orizzontale 48; sotto 1024px impilato. Nota: con altezza 960 il testo lascia ~210px sopra e sotto (spazio che Sara aveva segnalato eccessivo il 2026-11-30): decisione aperta.
- 2 Blocco Affidabilità FANUC: titolo 56/66 (mb 32), sottotitolo 28/39 (mb 64), filetto 186x1px scuro, 64px prima dei loghi. Responsive: 44/52 sotto 1200px, 40/48 sotto 1024px, 32/40 su mobile (INFERENZA).
- 3 CTA header: desktop termina a x1351 (padding destro 74); mobile logo a x16 y33 e CTA a tutta larghezza sotto, a y76.
- 4 Form: area di testo 199px; telefono con selettore del prefisso e bandiera decorativa (testo a 132px, altezza 60 per mantenere il passo di 107).
- Aggiornati: fonti-sezioni.md, visual-audit.md, richiesta-materiali.md (immagine banner 3:2, min 2850x1920), asset-manifest.md, release-checklist.md, README del pacchetto Drupal.

## 2026-12-03 · Banner iperammortamento: altezza 960px confermata
- Fonte: CLIENTE (Sara: "Sì, 960px"). Stato: APPROVATO.
- Il banner resta alto 960px come la fonte (home fanuc.eu). Con 960 il testo (538px) lascia ~210px sopra e sotto: accettato. Sostituisce per questo banner l'altezza dal contenuto del 2026-11-30; il padding unico --pad-box (70px) resta per la sezione form.
- Nessuna modifica al codice. Aggiornati fonti-sezioni.md, visual-audit.md, release-checklist.md.
