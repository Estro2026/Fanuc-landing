# Fonti di ogni sezione — da quale pagina fanuc.eu è presa

> Aggiornato: 2026-12-03 · wireframe `wireframe-conversione`. Il 2026-12-03 sono stati allineati alla fonte i punti 1–4 della versione del 12-02: banner iperammortamento, blocco Affidabilità, CTA dell'header, form (area di testo e telefono)
> Wireframe online: https://estro2026.github.io/Fanuc-landing/wireframe/
> Etichette: **MATERIALE** = preso da una pagina fanuc.eu (struttura, misure, comportamento) · **RICERCA** = dato verificato su fanuc.eu · **PROPOSTA** = scelta nostra · **INFERENZA** = dedotto, da confermare.

**Cosa significa "preso da":** per ogni sezione abbiamo ripreso da quella pagina il *componente* (struttura, misure, comportamento). Il **copy non è copiato dalle pagine**: i testi sono una PROPOSTA diretta, con fatti tecnici da fanuc.eu/it-it/serie-crx e keyword/frasi dagli annunci Google Ads (vedi ultima tabella).

**Come sono state rilevate le misure:** con DevTools, riaprendo ogni pagina il 2026-12-02, a viewport 1440×900. Attenzione: quando la pagina ha la barra di scorrimento verticale la larghezza utile è **1425px** (contenuto 1185px tra margini di 120); senza barra è **1440px** (contenuto 1200px). Le due letture sono lo stesso layout: per questo si trovano sia 563 sia 570 px per le colonne del form, sia 374 sia 379 px per le tessere.

## Riepilogo

| # | Sezione del wireframe | Pagina fanuc.eu | Componente |
|---|---|---|---|
| 0 | Header | `/it-it/fanuc-iper-ammortamento-2026` | Header: fascia colore + barra bianca, logo, CTA |
| 1 | Hero | `/it-it/fanuc-iper-ammortamento-2026` | Hero testo a sinistra + immagine a destra |
| – | Menu intermedio (barra ancore) | `/it-it/fanuc-iper-ammortamento-2026` | Barra "Overview" sticky |
| 2 | Il problema delle PMI | `/it-it/prodotto/robot/crx-10ia` | "Ti presentiamo la serie CRX": media 16:9 + testo |
| 3 | 8 motivi per scegliere CRX | `/it-it/fanuc-iper-ammortamento-2026` | "Vantaggi principali": carosello di card |
| 4 | Cobot per handling, saldatura e pallettizzazione | `/it-it/applicazioni` | Griglia di tessere gialle per applicazione |
| 5 | Iperammortamento 2026 | `/it-it` (home) | Banner con immagine e pannello scuro semitrasparente |
| 6 | Affidabilità FANUC, assistenza in Italia | `/it-it/costruisci-il-tuo-futuro-con-fanuc` | Blocco centrato: titolo, testo, filetto |
| 7 | Parla con un esperto (form) | `/it-it/descrizione-del-prodotto` | Form "Contattaci" a due colonne |
| – | Footer | `/it-it/fanuc-iper-ammortamento-2026` | Footer a colonne, social, link legali |
| – | FAQ | nessuna pagina indicata | Elenco apribile: **PROPOSTA** (vedi nota in fondo) |

---

## 0 · Header — `/it-it/fanuc-iper-ammortamento-2026`

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Fascia colore in alto | 32px | 32px |
| Barra bianca | 120px | 120px |
| Logo | 251×56 a x120, y64 | 251×56 a x120, y64 |
| CTA | padding 15/34, 16/22 bold maiuscolo, altezza 54 | uguale |
| Posizione CTA (desktop) | termina a x1351 | termina a x1351 (allineata il 2026-12-03: padding destro 74 = 48 + 26) |

**Mobile (375px), allineato il 2026-12-03:** come su fanuc.eu il logo sta a x16, y33 (127×32) e la CTA va sotto, a tutta larghezza, a x16, y76: 343px nel wireframe (341 + 2 di margine nella fonte). L'altezza è 43 contro 63 della fonte, solo perché il nostro testo ("Parla con un esperto") sta su una riga e quello della fonte su due. Altezza totale dell'header: 135px.

## 1 · Hero — `/it-it/fanuc-iper-ammortamento-2026`

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Altezza | 747px | 748px (`100svh` − header) |
| Immagine | 712×477 a x713 | 713×476 a x713 |
| H1 | 56/66 bold, largo 540, margine sotto 32 | 56/66 (scala con l'altezza dello schermo), largo 541 |
| Lead | 28/39,2, margine sopra 28 | 28/39,2 |
| CTA | padding 15/34, altezza 52–54 | padding 15/34, altezza 54 |

Aggiunte nostre (PROPOSTA): scalatura fluida per zoom del browser e schermi bassi. La freccia di scorrimento (cerchio giallo 40×40) è stata rilevata sulla pagina ROBOSHOT Plast, non verificata sulla pagina Iperammortamento.

## Menu intermedio — `/it-it/fanuc-iper-ammortamento-2026`

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Altezza barra | 76px, sticky, fondo scuro | 76px, sticky, fondo al vivo |
| Voci | 16/24, a x140, x349, x539, x612 (gap 44) | 16/24, a x140 con gap 44 |
| CTA "Contattaci" | 161×54, termina a x1303 | 161×54, termina a x1303 |

Voci diverse (nostre): Vantaggi, Applicazioni, Iperammortamento, FAQ, perché le sezioni sono diverse. Sotto 1024px diventa pulsante "SEZIONI" con tendina: **PROPOSTA**, non presente su fanuc.eu.

## 2 · Il problema delle PMI — `/it-it/prodotto/robot/crx-10ia`

Componente "Ti presentiamo la serie CRX" (H3 sulla pagina). Rilevato il 2026-12-02.

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Media | 593×333 (16:9) a x120 | 593×333 a x120 |
| Pulsante play | 60×60 giallo, al centro del media | 60×60, al centro |
| Testo | a x753 (media + 40px), largo 553 | a x753 |
| Titolo | 32/40 bold, margine sotto 16 | 32/40 |
| Testo | 20/28 | 20/28 |

Contenuto: nella pagina il testo è "I nostri cobot CRX sono sicuri, flessibili, veloci da implementare e facili da programmare…". Nel wireframe il testo è **PROPOSTA**: tre punti (mancano persone, compiti ripetitivi, paura della complessità) e una frase di chiusura.

## 3 · 8 motivi per scegliere CRX — `/it-it/fanuc-iper-ammortamento-2026`

Componente "Vantaggi principali": 4 card nella pagina, carosello con freccia e barra. Nel wireframe le card sono 8.

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Card | 384×405, padding 32/20/36 | 384×406, padding 32/20/36 |
| Passo tra card | 410px (gap 26) | 410px |
| Pittogramma / media | 172×172 | 172×172 |
| Titolo card | 28/39,2, centrato | 28/39,2, centrato |
| Freccia "Avanti" | cerchio giallo 40×40, sul bordo destro del contenuto | cerchio 40×40, stesso punto |
| Barra a segmenti | segmento attivo 6px, inattivi 2px, tondi | uguale |

Comportamento ripreso: all'inizio solo "Avanti"; "Precedente" compare dopo aver avanzato. Questo secondo passaggio l'ho verificato cliccando "Avanti" sul carosello di `/it-it/serie-crx`, che usa lo stesso componente: "Precedente" compare a sinistra, sul bordo del contenuto. Differenze: nello slot media il wireframe ha un segnaposto immagine (fanuc.eu ha un pittogramma); i segmenti sono larghi 230px (valore su serie-crx), su Iperammortamento sono 300px perché i segmenti sono 2: la larghezza dipende dal numero di slide.

## 4 · Cobot per handling, saldatura e pallettizzazione — `/it-it/applicazioni`

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Griglia | 3 colonne, gap 32 | 3 colonne, gap 32 |
| Tessera | 379×112 (contenitore 1200) | 374×112 (contenitore 1185) |
| Padding interno | 0 16 0 15 | 0 16 0 15 |
| Immagine | 120×80 | 120×80 |
| Etichetta | 16/22 bold maiuscola, margine sinistro 16 | uguale |
| Fondo | giallo #FED100 | grigio (fase wireframe) |
| Angolo tagliato | triangolo di 18px ruotato di 45° (taglio ≈ 25px) | taglio di 24px |

La differenza di 5px sulla larghezza della tessera dipende solo dalla barra di scorrimento (1425 contro 1440): a parità di condizioni la tessera è 379. Non c'è il pulsante "VEDI TUTTI" (129×32): lo abbiamo tolto perché porta fuori dalla landing. Le 6 voci (Metalmeccanica, Food & Beverage, Logistica e packaging, Elettronica, Automotive, Medicale) vengono da `/it-it/serie-crx` (RICERCA).

## 5 · Iperammortamento — `/it-it` (home)

Componente: banner con immagine e **pannello scuro #06161F con opacity 0,8**. In home ce ne sono sei, con il pannello a sinistra o a destra. Quelli con pannello a destra, come nel wireframe, sono "Aumento dell'efficienza, della precisione e della produttività" e "Dai forma al tuo futuro con FANUC".

| Misura | fanuc.eu (home) | Wireframe (dal 2026-12-03) |
|---|---|---|
| Larghezza banner | a tutta larghezza (1425) | a tutta larghezza (1425) |
| Altezza | 960px | 960px (`min-height`) |
| Pannello | 713 a x713, #06161F, opacity 0,8 | 713 a x713, grigio #262626, opacity 0,8 |
| Testo | a 96px dal bordo del pannello, H2 42/52, largo 471 | a x809 (96 dal bordo), H2 42/52, largo 475 |
| Padding del pannello | — (testo centrato in altezza) | sopra e sotto 70 (`--pad-box`), a sinistra 96, a destra 142 |

Responsive (non rilevato sulla fonte, scelte nostre): sotto 1200px il padding orizzontale del pannello passa a 48; sotto 1024px immagine e pannello si impilano (immagine alta 360, 246 su mobile) e il pannello diventa pieno, senza opacità, perché non è più sopra l'immagine.

Attenzione: con altezza 960 il testo (538px) lascia circa 210px sopra e sotto. È ciò che fa la fonte, ma torna a essere lo spazio che hai segnalato il 2026-11-30 come eccessivo. Se si preferisce l'altezza dal contenuto basta togliere il `min-height`.

L'indirizzo che hai indicato contiene i parametri di una campagna Google Ads (`gclid` e altri). Non l'ho aperto con quei parametri, per non generare un clic sulla campagna: ho aperto la home senza parametri. Senza parametri la home non cita l'iperammortamento: se con i parametri compare un blocco dedicato, dimmi quale.

## 6 · Affidabilità FANUC — `/it-it/costruisci-il-tuo-futuro-con-fanuc`

Rilevato il 2026-12-02, allineato il 2026-12-03.

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Titolo | 56/66 bold, centrato, margine sotto 32 (H1 nella pagina) | 56/66 bold, centrato, margine sotto 32 (H2 nella nostra pagina, che ha un solo H1) |
| Sottotitolo | 28/39 regolare, centrato, margine sotto 64 | 28/39,2 regolare, centrato, margine sotto 64 |
| Filetto | 186×1px, #06161F, centrato | 186×1px, #262626 (scuro del wireframe), centrato |
| Spazio dopo il filetto | 64px | 64px (prima della riga dei loghi) |

Scelte nostre: la fonte limita titolo e sottotitolo a 820px, il wireframe no (regola del 2026-11-30: titoli e testi fino ai margini). Responsive non rilevato sulla fonte: titolo 44/52 sotto 1200px, 40/48 sotto 1024px, 32/40 su mobile (INFERENZA). Il contenitore bianco con padding 0 26 della fonte non serve: il fondo è già bianco.

## 7 · Parla con un esperto (form) — `/it-it/descrizione-del-prodotto`

Componente "Contattaci". Rilevato il 2026-12-02.

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Sezione | fondo giallo, padding 70 sopra e sotto | padding 70 |
| Titolo | 42/52 bold, margine sotto 32 | 42/52 |
| Titoli di gruppo ("Informazioni personali" / "commerciali") | 22/30, margine sotto 32 | 22/30 |
| Colonne | 570 (a x120 e x750), gap 60 (contenitore 1200) | 563 (a x120 e x742) (contenitore 1185) |
| Campo | altezza 60, padding-left 33, 16/20 peso 500 | uguale |
| Passo tra campi | 107px | 107px |
| Etichetta a linguetta | 12/16, peso 500, a x+33 dal campo | uguale |
| Area di testo | 199px | 199px (allineata il 2026-12-03) |
| Telefono | padding-left 70, selettore con bandiera, altezza 57 | selettore del prefisso con bandiera, testo a 132, altezza 60 (come gli altri campi) |
| Pulsante INVIA | 111×54, padding 15/34, fondo #06161F | 113×54, fondo scuro |

Campi ripresi tali e quali: Nome, Cognome, E-mail, Paese, Numero di telefono, Seleziona la tua richiesta, Azienda, Titolo, Specificare il proprio interesse, privacy e cookie policy, consenso marketing. Telefono: nel wireframe la bandiera è decorativa (in tre grigi) e il selettore ha sei prefissi di esempio (+39, +49, +33, +34, +41, +43); in Drupal il widget cambia la bandiera con il paese e propone tutti i paesi. L'altezza è 60 e non 57 per mantenere il passo di 107px tra i campi. Menu a tendina: freccia a 24px dal bordo (PROPOSTA: il componente fanuc.eu usa un proprio selettore).

## Footer — `/it-it/fanuc-iper-ammortamento-2026`

| Misura | fanuc.eu | Wireframe |
|---|---|---|
| Padding | 60 sopra, 16 sotto | 60 / 16 |
| Titolo colonna | 12px, margine sotto 24 | 12/16, margine 24 |
| Link | 14/26 bold, passo 38px | 14/26 bold, passo 38px |
| Cerchi social | 30×30 | 30×30 (lettere F · Y · L al posto delle icone) |
| Link legali | 12px peso 500 | 12/16 peso 500 |
| Altezza | 581px | 383px |
| Colonne | 7 colonne con l'intero sito (Prodotti, Soluzioni, Servizio clienti, Education, Notizie, Informazioni, Contatti) | 5 colonne con link alle sezioni della landing |

Il footer è più basso perché abbiamo tolto i link che portano fuori dalla landing (PROPOSTA). Restano verso fanuc.eu, in nuova scheda, i link legali e social.

---

## Da dove arriva il copy

| Sezione | Origine del testo |
|---|---|
| Hero | PROPOSTA. Lead ripreso dagli annunci Google Ads ("La semplicità di un cobot con l'affidabilità della robotica FANUC"); dati da serie-crx |
| Problema PMI | PROPOSTA (3 punti); "automatizzi un passo alla volta" dagli annunci |
| 8 motivi | PROPOSTA; fatti tecnici da `/it-it/serie-crx` (30 kg, ±0,03 mm, 8 anni, Food NSF-H1, sensori di forza, 200–240 V, drag & drop, EOAT) |
| Applicazioni | PROPOSTA; sei settori da serie-crx; "turni non presidiati", "piccoli lotti misti" dagli annunci |
| Iperammortamento | PROPOSTA; descrizione generale da `/it-it/fanuc-iper-ammortamento-2026`, da validare con un consulente fiscale. Nessuna aliquota |
| Affidabilità FANUC | PROPOSTA; "test di vita accelerati" da serie-crx; "assistenza in Italia" dagli annunci |
| Form | Campi e voci da `/it-it/descrizione-del-prodotto`; consenso marketing ripreso dalla stessa pagina; voci del menu "richiesta" PROPOSTA |
| FAQ | PROPOSTA; nessun componente fanuc.eu indicato: elenco apribile nativo, 7 domande |

Dettaglio dei claim e dello stato di verifica: `docs/claims-ledger.md`. Keyword: `docs/02-research/keyword-landing-crx.md`.

## Punti ancora da decidere

Allineati il 2026-12-03: banner iperammortamento, blocco Affidabilità FANUC, CTA dell'header (desktop e mobile), area di testo e telefono del form.

1. **Indirizzo della home con parametri Google Ads:** confermare quale blocco della home è l'iperammortamento. Il wireframe usa la variante con pannello a destra.
2. **FAQ:** indicare un componente di riferimento su fanuc.eu, oppure confermare la proposta.
3. **Altezza del banner iperammortamento:** 960px come la fonte, oppure altezza dal contenuto (vedi nota nella sezione 5).
