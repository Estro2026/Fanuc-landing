# Asset Manifest — FANUC CRX Landing (versione wireframe)

> Aggiornato: 2026-12-03 (banner a tutta larghezza) · riferimento: wireframe `wireframe-conversione`, pagina dal commit `143610d`
> Sostituisce il manifest del 2026-11-17, scritto per il mockup (video, pittogrammi CANTO, Druk Medium, tagline).
> Nel wireframe **non c'è nessun asset FANUC caricato da server esterni**: tutte le immagini sono segnaposto. Specifiche e priorità: `docs/06-handoff/richiesta-materiali.md`.

Stati: **IN USO** (nel wireframe) · **SEGNAPOSTO** (sostituire) · **MISSING** (da ricevere dal cliente) · **DA CONFERMARE**.

## Immagini e media

| ID | Sezione | Tipo | Misura nel wireframe | Min. richiesto (2×) | Stato | Note |
|---|---|---|---|---|---|---|
| hero-img | Hero | Immagine 3:2 | 713×476 (mobile 375×246) | 2000×1334 | SEGNAPOSTO / MISSING | Robot CRX accanto a un operatore, soggetti al centro. Niente video |
| problema-media | Problema PMI | Video 16:9 con play 60px (o immagine) | 593×333 | video 1920×1080; poster 1186×666 | SEGNAPOSTO / MISSING | Video di presentazione serie CRX: usare quello di fanuc.eu (autorizzazione) o uno dedicato. Sottotitoli `.vtt` |
| benefit-1 … benefit-8 | 8 benefit (carosello) | Immagine 1:1 | 172×172 | 344×344 | SEGNAPOSTO / MISSING | Soggetti: CRX-30iA con carico · CRX in linea · presa e posizionamento · CRX Food · contatto e arresto · installazione · tablet teach pendant · pinza Schmalz. In alternativa pittogrammi SVG ufficiali |
| app-1 … app-6 | Applicazioni | Immagine 3:2 | 120×80 | 240×160 | SEGNAPOSTO / MISSING | Metalmeccanica · Food & Beverage · Logistica e packaging · Elettronica · Automotive · Medicale |
| banner-iper | Iperammortamento | Immagine 3:2 a tutta larghezza | 1425×960 (tablet 360 di altezza, mobile 246) | 2850×1920 | SEGNAPOSTO / MISSING | Soggetto nella metà sinistra: a destra c'è il pannello con opacity 0,8 |
| loghi-clienti (×5) | Perché FANUC | Loghi SVG | 224×80 ciascuno | SVG | SEGNAPOSTO / **BLOCCATO** | Senza autorizzazione scritta del cliente non pubblicabili |
| icone-social (×3) | Footer | Icone SVG | cerchio 30×30 | SVG | **SEGNAPOSTO** | Oggi sono le lettere F · Y · L dentro il cerchio. Servono le icone Facebook, YouTube, LinkedIn come su fanuc.eu |

## Logo, font, colori

| ID | Dove | Tipo | Stato | Note |
|---|---|---|---|---|
| logo-fanuc | Header | SVG, 251×56 (mobile 127×32), reso in grigio scuro nel wireframe | **IN USO** | `assets/fanuc-logo.svg` (viewBox ritagliato 393×112, rosso #C32C30 nel file). In produzione: confermare che è il file ufficiale |
| font-din-pro | Globale | WOFF2 Regular/Medium/Bold | **DA CONFERMARE** | Il wireframe usa Arial. fanuc.eu usa DIN Pro: verificare che il tema Drupal lo carichi già e che la licenza copra il dominio |
| palette | Globale | Variabili CSS in `.wf { … }` | **DA CONFERMARE** | Wireframe in grigi: `--ink #262626`, `--accent #BFBFBF`, `--line #CCCCCC`, `--band #F2F2F2`, `--ph #D9D9D9`. Reali da scegliere: tema fanuc.eu (giallo #FED100, blu scuro #06161F) oppure Brand Platform (#FFD702, #C32C30, #000000) |

## Documenti e collegamenti

| ID | Dove | Stato | Note |
|---|---|---|---|
| privacy-policy | Form, footer | **DA CONFERMARE** | Link a fanuc.eu/it-it/informativa-sulla-privacy-e-sui-cookie. Confermare che copre i dati del form (nome, cognome, e-mail, paese, telefono, azienda, titolo, interesse) |
| link-legali-footer | Footer | **IN USO** | Condizioni di utilizzo, privacy e cookie, termini e condizioni di acquisto, canali segnalazione conformità, note legali: tutti verso fanuc.eu, in nuova scheda |
| link-social | Footer | **IN USO** | Facebook FanucEurope · YouTube @FANUCEurope · LinkedIn fanuc-europe, in nuova scheda |
| endpoint-form | Form | **MISSING** | CRM o sistema di destinazione, e-mail di notifica. Nel wireframe il submit è bloccato |
| cookie-banner | Globale | **MISSING** | Strumento di consenso da definire (lo stesso di fanuc.eu?) |

## Non più usati in questa versione

Presenti nel manifest del 17 novembre, ora **tolti dal wireframe**: font Druk Medium, tagline "Automation has a name.", video hero, 8 video benefit con poster, foto hero CANTO, 6 pittogrammi CANTO (sfide e perché FANUC), testimonianza Bonvicini (foto, citazione, liberatoria). Restano validi solo per il mockup di brand (branch `main`).
