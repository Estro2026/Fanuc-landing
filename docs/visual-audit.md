# Visual Audit — FANUC CRX Landing (versione wireframe)

> Aggiornato: 2026-12-03 (punti allineati alla fonte: banner, blocco Affidabilità, CTA header, form) · riferimento: wireframe `wireframe-conversione`, pagina dal commit `143610d`
> Sostituisce l'audit del 2026-11-17, che era vuoto ("DA MISURARE") e riguardava il mockup (Druk Medium, Smart Square, #FFD702).
> Questa volta le misure sono **reali**: rilevate con DevTools su fanuc.eu e sul wireframe, a viewport 1440×900 (larghezza utile 1425px per la barra di scorrimento).

**Fonti di riferimento (fanuc.eu):** `/it-it/campagna/scopri-roboshot-a-plast-2026`, `/it-it/fanuc-iper-ammortamento-2026`, `/it-it/descrizione-del-prodotto`, `/it-it/serie-crx`, `/it-it/applicazioni`, `/it-it/prodotto/robot/crx-10ia`, `/it-it`, `/it-it/costruisci-il-tuo-futuro-con-fanuc`. Quale pagina è la fonte di ogni sezione: `docs/03-design/fonti-sezioni.md`.
**Barra di scorrimento:** con la barra verticale la larghezza utile è 1425px (contenuto 1185), senza è 1440px (contenuto 1200). Le differenze di 5–15px tra una lettura e l'altra dipendono solo da questo.
**Esiti:** OK = coincide · DELTA VOLUTO = scostamento deciso (con la richiesta di Sara) · DA DECIDERE = scostamento da valutare · PENDING = non ancora verificato.

## 1. Layout e header (desktop 1440px)

| Componente | Riferimento fanuc.eu | Wireframe | Delta | Esito |
|---|---|---|---|---|
| Margini laterali / contenuto | 120px / 1185px | 120px / 1185px | 0 | OK |
| Fascia colore in alto | 32px | 32px | 0 | OK |
| Barra header | 120px | 120px | 0 | OK |
| Logo | 251×56 a x120 y64 | 251×56 a x120 y64 | 0 | OK |
| CTA header | padding 15/34, 16/22 bold, altezza 54, termina a x1351 | padding 15/34, 16/22 bold, altezza 54, termina a x1351 | 0 | OK (posizione allineata il 2026-12-03: era x1378) |
| Distanza tra moduli | 84px | 84px (hero → barra → moduli: 84 + 76 + 84) | 0 | OK |
| Barra ancore | 76px | 76px, sfondo al vivo, testo a x140, CTA fino a x1303 | 0 | OK |

## 2. Hero

| Componente | Riferimento (ROBOSHOT Plast) | Wireframe | Delta | Esito |
|---|---|---|---|---|
| Altezza hero | 747px | 748px (`100svh` − header) | +1 | OK |
| Immagine | 713×476 a x713 | 713×476 a x713 | 0 | OK |
| H1 | 56/66 bold | 55,8/65,8 (scala con l'altezza dello schermo) | −0,2 | OK |
| Lead | 28/39,2 | 27,9/39,1 | −0,1 | OK |
| Allineamento testo ↔ immagine | centrati tra loro | centro verticale uguale (526) a 100%; verificato anche a 1152×650, 960×540, 1920×960 | 0 | OK |
| Hero nella viewport con zoom | — | 100%, 125%, 150%: sì · 175% (823×460): esce di ~30px, solo la nota con asterisco | — | DA DECIDERE |

## 3. Sezioni

| Componente | Riferimento | Wireframe | Delta | Esito |
|---|---|---|---|---|
| H2 | 42/52 bold | 42/52 bold | 0 | OK |
| Carosello: larghezza card / passo | 384px / 410px (gap 26) | 384px / 410px | 0 | OK |
| Carosello: slot media | pittogramma 172×172 | 172×172 | 0 | OK |
| Carosello: card, padding | 32/20/36 | 32/20/36 | 0 | OK |
| Carosello: freccia | cerchio 40px, chevron sottile, a cavallo del bordo | 40px, stesso comportamento (solo Avanti all'inizio) | 0 | OK |
| Carosello: altezza card | 405px (pagina Iperammortamento, "Vantaggi principali") | 406px | +1 | OK |
| Tessera applicazione | 379×112, gap 32, immagine 120×80 (pagina senza barra di scorrimento: contenitore 1200) | 374×112 a 1425 utili; a 1440 utili sarebbe 379 | 0 a parità di larghezza | OK (la differenza di 5px è solo la barra di scorrimento) |
| FAQ: domanda | — | 28/39,2, riga alta 79px | — | PENDING (nessun componente di riferimento indicato) |
| Banner iperammortamento: larghezza (home) | a tutta larghezza, 1425px | 1425px | 0 | OK (allineato il 2026-12-03; prima 1185) |
| Banner: altezza | 960px | 960px (`min-height`) | 0 | OK (prima 678). Con 960 il testo lascia ~210px sopra e sotto: vedi nota in `fonti-sezioni.md` |
| Banner: pannello | 713px a x713, #06161F, opacity 0,8 | 713px a x713, grigio #262626, opacity 0,8 | colore | OK (colore grigio per il wireframe) |
| Banner: testo | a 96px dal bordo del pannello, largo 471, H2 42/52 | a x809 (96 dal bordo), largo 475, H2 42/52 | +4 | OK |
| Perché FANUC: titolo | 56/66 bold centrato (`/costruisci-il-tuo-futuro-con-fanuc`, H1 nella pagina) | 56/66 bold centrato (H2), margine sotto 32 | 0 | OK (allineato il 2026-12-03; prima 42/52) |
| Perché FANUC: sottotitolo | 28/39 regolare, margine sotto 64 | 28/39,2, margine sotto 64 | 0 | OK (prima 20/28) |
| Perché FANUC: filetto | 186×1px scuro #06161F | 186×1px #262626, 64px prima dei loghi | colore | OK (prima 140×3 grigio chiaro) |
| Problema PMI: media + testo | media 593×333, play 60, testo a x753 largo 553, titolo 32/40, testo 20/28 (`/prodotto/robot/crx-10ia`) | identico | 0 | OK |
| Form: colonne e campi | colonne 570 (x120 e x750), campi 570×60, area di testo 199 (`/descrizione-del-prodotto`, senza barra di scorrimento) | colonne 563, campi 563×60, area di testo 199 | −7 (barra) · 0 (area di testo) | OK (area di testo allineata il 2026-12-03; prima 140) |
| Form: telefono | selettore con bandiera, padding-left 70, altezza 57 | selettore del prefisso con bandiera decorativa, testo a 132, altezza 60 | +62 · +3 | OK con deroga: altezza 60 per il passo di 107px; il widget reale occuperà meno spazio |

## 4. Form

| Componente | Riferimento (Iperammortamento) | Wireframe | Delta | Esito |
|---|---|---|---|---|
| Padding sezione sopra e sotto | 70px | 70px (variabile `--pad-box`) | 0 | OK |
| Titolo sezione | 42/52, mb 32 | 42/52 | 0 | OK |
| Testo introduttivo | 18/25,2 | 18/25,2 | 0 | OK |
| Titolo gruppo | 22/30, mb 32 | 22/30 | 0 | OK |
| Colonne | 563px, seconda a x742 | 563px, seconda a x742 | 0 | OK |
| Campo | 563×60, padding-left 33, bordo 1px #ccc | 563×60, padding-left 33 | 0 | OK |
| Passo verticale tra campi | 107px | 107px | 0 | OK |
| Etichetta a linguetta | 12/16, peso 500, spaziatura 0,5px | 12/16, peso 500, spaziatura 0,5px | 0 | OK |
| Pulsante INVIA | 111×54, padding 15/34 | 113×54, padding 15/34 | +2 | OK |
| Freccia del menu a tendina | — | a 24px dal bordo destro | — | PENDING (da confrontare con il tema reale) |
| Campi extra rispetto a fanuc.eu | — | nessuno: stessi campi del componente "Contattaci" | — | OK |

## 5. Footer

| Componente | Riferimento | Wireframe | Delta | Esito |
|---|---|---|---|---|
| Padding | 60 sopra / 16 sotto | 60 / 16 | 0 | OK |
| Titolo colonna | 12px, mb 24 | 12/16, mb 24 | 0 | OK |
| Link colonna | 14/26 bold, passo 38px | 14/26 bold, passo 38px | 0 | OK |
| Cerchi social | 30×30 | 30×30 (con lettere F · Y · L al posto delle icone) | 0 | OK (icone da inserire) |
| Link legali | 12px, peso 500 | 12/16, peso 500 | 0 | OK |
| Altezza footer | 581px | 383px | −198 | DELTA VOLUTO (meno link: la landing non deve far uscire l'utente) |
| Colore fondo | #06161F | #262626 | colore | OK (grigio per il wireframe) |

## 6. Mobile (375px)

| Componente | Riferimento | Wireframe | Esito |
|---|---|---|---|
| Margini | 16px | 16px | OK |
| Logo | 127×32 | 127×32 | OK |
| H1 / lead | 32/40 / 22/30,8 | 32/40 / 22/30,8 | OK |
| Header: posizione CTA | sotto il logo, larghezza piena (341×63), logo a x16 y33, CTA a x16 y76 | sotto il logo, larghezza piena (343×43), logo a x16 y33, CTA a x16 y76 | +2 · −20 (testo su una riga) | OK (allineato il 2026-12-03; altezza 43 perché il testo sta su una riga) |
| Pagina senza scorrimento orizzontale | — | sì (larghezza 375 = viewport) | OK |
| Menu ancore | — | pulsante "SEZIONI" con tendina; "Contattaci" sempre visibile | OK |
| Carosello | — | swipe + barra a segmenti, frecce nascoste | OK |

## 7. Font e colori

| Voce | Riferimento | Wireframe | Stato |
|---|---|---|---|
| Font | DIN Pro | Arial | **DA CONFERMARE** — verificare il tema Drupal e la licenza |
| Inchiostro / scuro | #06161F | #262626 | grigio per scelta (fase wireframe) |
| Accento | giallo #FED100 | #BFBFBF | grigio per scelta (fase wireframe) |
| Palette finale | tema fanuc.eu oppure Brand Platform (#FFD702, #C32C30, #000000) | — | **DA CONFERMARE** |

## Aperti

Allineati il 2026-12-03: banner iperammortamento (home a tutta larghezza), blocco "Perché FANUC", CTA dell'header (desktop e mobile), area di testo e telefono del form.

1. Altezza del banner iperammortamento: 960px come la fonte o dal contenuto (con 960 il testo lascia ~210px sopra e sotto).
2. Zoom 175%: accettare l'uscita di 30px della nota in hero, oppure compattare ancora.
3. Colori e font reali: ripetere l'audit a colori e con DIN Pro, perché cambiano wrapping e altezze.
4. Controllo a 1024, 1280 e 320px: eseguiti il 2026-12-03 solo 768, 1100 e 1440 per le parti modificate; 1024, 1280 e 320 non ancora.
5. Confronto con il tema Drupal reale una volta disponibile.
6. FAQ: nessun componente di riferimento indicato. Home con parametri Google Ads: blocco da confermare (vedi `docs/03-design/fonti-sezioni.md`).
