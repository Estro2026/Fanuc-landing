# Release Checklist — FANUC CRX Landing (versione wireframe → Drupal)

> Aggiornato: 2026-12-03 · riferimento: wireframe `wireframe-conversione`, pagina dal commit `143610d`
> Sostituisce la checklist del 2026-11-17, scritta per il mockup Vue (Druk Medium, `VITE_LEAD_ENDPOINT`, S01–S07 del mockup).
> Il wireframe è online su https://estro2026.github.io/Fanuc-landing/wireframe/. Lo sviluppo avviene in **Drupal**: gli item tecnici sono scritti per quel contesto.

## 🔴 BLOCKERS — la pubblicazione è bloccata finché non sono risolti

Materiali (dettaglio e misure in `docs/06-handoff/richiesta-materiali.md`)
- [ ] **Immagine hero** 3:2 (min 2000×1334)
- [ ] **8 immagini benefit** 1:1 (min 344×344) oppure pittogrammi ufficiali
- [ ] **6 miniature applicazioni** 3:2 (min 240×160)
- [ ] **Immagine banner iperammortamento** 3:2 a tutta larghezza (min 2850×1920)
- [ ] **Media della sezione problema:** video di presentazione CRX (autorizzazione per quello di fanuc.eu, oppure video dedicato) con poster e sottotitoli `.vtt`
- [ ] **Icone social** SVG (oggi lettere F · Y · L)
- [ ] **Palette definitiva** (tema Drupal fanuc.eu oppure Brand Platform) e **font DIN Pro** confermato nel tema

Contenuti e legale
- [ ] **Copy approvato** per iscritto (oggi PROPOSTA)
- [ ] **Claim "8 anni senza manutenzione":** condizioni ufficiali FANUC per la nota con asterisco
- [ ] **Assistenza in Italia:** dettagli dichiarabili (sedi, tecnici, ricambi)
- [ ] **Formazione CRX gratuita:** conferma gratuità dell'e-learning su crx.fanuc.eu
- [ ] **Iperammortamento:** approvazione di un consulente fiscale e riferimento normativo (Legge 30/12/2025 n. 199, art. 1 commi 427–436 e atti attuativi). Nessuna aliquota in pagina
- [ ] **Privacy:** conferma che l'informativa di fanuc.eu copre i dati del form, oppure informativa dedicata; testo del consenso marketing
- [ ] **Cookie banner** conforme GDPR: strumento e configurazione

Tecnica (Drupal)
- [ ] **Componenti Drupal** del tema disponibili e riutilizzabili: hero testo + immagine, barra ancore sticky, media + testo, carosello vantaggi, griglia tessere, banner a tutta larghezza con pannello semitrasparente, blocco centrato, FAQ, form "Contattaci", header, footer
- [ ] **Destinazione del form:** CRM / sistema, e-mail di notifica, mappatura campi
- [ ] **Voci del menu "Seleziona la tua richiesta":** confermate o sostituite con quelle del CRM
- [ ] **Stati del form da definire:** conferma di invio (messaggio o pagina di ringraziamento), errori di validazione, errore di invio. Nel wireframe non esistono
- [ ] **URL, dominio, hosting** sull'istanza Drupal di fanuc.eu
- [ ] **Tracciamento:** GTM / GA4, tag di conversione Google Ads sull'invio del form, eventi (invio form, clic su "Parla con un esperto" e "Scopri se la tua azienda può accedere"). Solo dopo consenso

## 🟡 DA VERIFICARE prima del go-live

Responsive e zoom
- [ ] Controllo a 1024, 1280 e 320px (verificati finora: 1440, 1920, 768, 375; zoom 100%, 125%, 150%)
- [ ] **Banner iperammortamento:** altezza 960px come la fonte, che lascia ~210px sopra e sotto il testo; decidere se tenerla
- [ ] **Hero a zoom 175%:** a 823×460 la nota con l'asterisco esce di circa 30px dalla viewport. Decidere se accettabile
- [ ] Test su Safari iOS e Chrome Android (touch, swipe del carosello, tendina "SEZIONI")
- [ ] Confronto con il tema Drupal reale, non solo con le misure rilevate

Accessibilità
- [ ] Navigazione da tastiera: ordine di tab, focus visibile su frecce, segmenti del carosello, tendina "SEZIONI", FAQ
- [ ] Screen reader (VoiceOver / NVDA): carosello (frecce "Precedente"/"Avanti", segmenti "Vai alla slide n"), menu ancore (`aria-expanded`), form (etichette)
- [ ] **Contrasto** dopo la scelta dei colori reali, in particolare testo su giallo e testo bianco sul pannello scuro con opacity 0,8
- [ ] **`prefers-reduced-motion`:** lo scorrimento del carosello usa `behavior: smooth`; prevedere l'alternativa senza animazione
- [ ] Testi alternativi di tutte le immagini (da scrivere con le immagini reali)

Contenuti e qualità
- [ ] Verifica dei claim tecnici contro `docs/claims-ledger.md`
- [ ] Verifica keyword nei punti previsti (title, meta, H1, H2) contro `docs/02-research/keyword-landing-crx.md`
- [ ] PageSpeed / Core Web Vitals con le immagini reali (CLS e LCP della hero)
- [ ] Nessun errore in console in produzione
- [ ] Sitemap, canonical e metadati social, se necessari
- [ ] Stima di sviluppo (non ancora fatta)

## ✅ Implementato nel wireframe

Struttura (7 sezioni + header e footer) — ordine richiesto
- [x] Header: fascia 32px + barra 120px, logo 251×56, CTA "Parla con un esperto" (desktop: termina a x1351; mobile: sotto il logo a tutta larghezza)
- [x] 1 Hero: cos'è CRX e per chi è, CTA "Parla con un esperto", immagine fissa (niente video)
- [x] Barra ancore sticky al vivo; su tablet/mobile pulsante "SEZIONI" con tendina e "Contattaci" sempre visibile
- [x] 2 Problema PMI: 3 punti (mancano persone, compiti ripetitivi, paura della complessità)
- [x] 3 Otto benefit: carosello con frecce Drupal (Precedente solo dopo aver avanzato, Avanti fino all'ultima card), barra a segmenti, swipe su mobile
- [x] 4 Applicazioni per settore: 6 tessere
- [x] 5 Iperammortamento: banner a tutta larghezza 1425×960 come la home, pannello 713px con opacity 0,8; cos'è, perché CRX, cosa serve, CTA "Scopri se la tua azienda può accedere", nota "non è consulenza fiscale"
- [x] 6 Perché FANUC: blocco centrato con le misure della fonte (titolo 56/66, sottotitolo 28/39, filetto 186×1), 5 segnaposto loghi
- [x] 7 FAQ (7 domande) e form "Parla con un esperto" (stesso componente "Contattaci" di fanuc.eu: area di testo 199px, telefono con selettore del prefisso e bandiera)
- [x] Footer a colonne che non fa uscire dalla landing: i link portano alle sezioni; solo pagine legali e social si aprono in nuova scheda

Layout e misure
- [x] Misure rilevate su fanuc.eu a 1440px: margini 120, contenuto 1185, sezioni distanziate 84, padding contenitori 70 (mobile 56) — vedi `docs/visual-audit.md`
- [x] Titoli e testi a tutta larghezza fino ai margini
- [x] Hero fluida: resta nella viewport con lo zoom del browser fino al 150% e su schermi bassi
- [x] Breakpoint 1200 / 1023 / 767; mobile con margini 16
- [x] Menu a tendina del form con freccia a 24px dal bordo

Contenuto
- [x] Copy diretto, keyword del piano Google Ads in title, meta, H1, H2, card, FAQ
- [x] Nessuna statistica inventata, nessun prezzo o tempo promesso, nessuna aliquota
- [x] Registro delle istruzioni, richiesta materiali, claims ledger, asset manifest, audit visivo aggiornati

Tecnica
- [x] HTML semantico: un solo H1, heading in ordine, `lang="it"`, `section` con id, `details/summary` per le FAQ, etichette `for` nei campi
- [x] ARIA: `aria-expanded` sul menu, etichette su frecce e segmenti del carosello, `aria-current` sul segmento attivo
- [x] `scroll-margin-top` per le ancore con barra sticky
- [x] Build senza errori; nessun errore in console nelle prove in locale
- [x] Pacchetto per sviluppo: `FANUC-CRX_landing_Drupal_2026-12-02.zip` (HTML, CSS leggibile, JS vanilla, logo, README, documenti)
