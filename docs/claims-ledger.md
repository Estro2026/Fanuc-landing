# Claims Ledger — FANUC CRX Landing (versione wireframe)

> Aggiornato: 2026-12-02 · riferimento: wireframe `wireframe-conversione`, commit `143610d`
> Sostituisce il ledger del 2026-11-17, scritto per il mockup (nomi sezione e testi diversi).
> Tutti i claim tecnici devono essere verificati prima del go-live.

## Claim mostrati nella pagina

| Claim mostrato (testo del wireframe) | Sezione | Fonte | Condizioni / modelli | Stato |
|---|---|---|---|---|
| "La semplicità di un cobot con l'affidabilità della robotica FANUC" | Hero | Annunci Google Ads nov26–mar27 (MATERIALE cliente) | Frase di marketing, nessun dato verificabile | **APPROVAZIONE COPY** |
| "8 anni senza manutenzione*" (hero e card 2: "Progettato per 8 anni di funzionamento senza manutenzione") | Hero, benefit 2 | fanuc.eu/it-it/serie-crx — "8 anni di funzionamento senza manutenzione" (verificata 2026-11-26) | Su fanuc.eu non sono riportate condizioni. Nota con asterisco in hero: "Claim FANUC. Condizioni da verificare prima della pubblicazione." | **PENDING — verificare condizioni ufficiali** |
| "Sei modelli da 3 a 30 kg di carico, sbraccio fino a 1.756 mm" | Benefit 1 | serie-crx: CRX-3iA 3 kg … CRX-30iA 30 kg; sbraccio CRX-30iA 1.756 mm | Sei modelli standard; il 30 kg è solo CRX-30iA (e Food). Non dire che tutti arrivano a 30 kg | **VERIFIED (con disclaimer modello)** |
| "Ripetibilità ±0,03 mm" — "La stessa posizione, ciclo dopo ciclo" | Benefit 3 | serie-crx: "ripetibilità fino a +/- 0,03 mm" | Ripetibilità, non precisione assoluta; dipende dal modello | **VERIFIED (con disclaimer modello)** |
| "Modelli Food con lubrificante NSF-H1 idoneo al contatto alimentare" | Benefit 4 | serie-crx: schede CRX Food (NSF-H1) | Solo i modelli Food. Nessun numero di certificato riportato | **VERIFIED — solo modelli Food** |
| "Il robot sente il contatto, senza hardware o software aggiuntivi" | Benefit 5 | serie-crx: sensori di forza interni di serie, "senso del tatto" | Non promettere sicurezza assoluta; la FAQ rimanda alla valutazione dei rischi | **VERIFIED (con disclaimer sicurezza)** |
| "Nessuna superficie speciale: il controllore va su una presa standard" (200-240 V) | Benefit 6 | serie-crx: controllore 200–240 V, nessuna superficie speciale | Non equivale a compatibilità universale: verifiche di impianto | **VERIFIED (con disclaimer)** |
| "Guidi il braccio a mano e salvi le posizioni sul tablet" (drag & drop) | Benefit 7 | serie-crx: insegnamento manuale guidato, drag & drop, tablet | Mostrare solo UI autentica FANUC | **VERIFIED** |
| "Pinze, accessori e plug-in approvati FANUC, pronti da integrare" | Benefit 8 | serie-crx: EOAT, accessori e plug-in approvati da FANUC | Non dichiarare compatibilità con qualsiasi periferica | **VERIFIED** |
| Settori: Metalmeccanica, Food & Beverage, Logistica e packaging, Elettronica, Automotive, Medicale; applicazioni: carico e scarico CNC, saldatura, pallettizzazione | Applicazioni | serie-crx: elenco settori e applicazioni (saldatura ad arco, pallettizzazione, asservimento macchine, assemblaggio…) | "Turni non presidiati", "più ore macchina", "piccoli lotti misti" vengono dagli annunci Google Ads (MATERIALE), non da serie-crx | **VERIFIED (settori) · APPROVAZIONE COPY (frasi)** |
| Iperammortamento 2026: "Un incentivo fiscale che aumenta il valore ammortizzabile dei beni strumentali per l'industria digitale" | Iperammortamento | fanuc.eu/it-it/fanuc-iper-ammortamento-2026; Legge 30/12/2025 n. 199, art. 1 commi 427–436 | Solo descrizione generale. **Aliquote NON inserite.** | **PENDING — approvazione consulente fiscale** |
| "I robot collaborativi sono tra i prodotti FANUC indicati per l'incentivo" | Iperammortamento | fanuc.eu/it-it/fanuc-iper-ammortamento-2026 (robotica industriale) | Dipende da bene, investimento e requisiti: nota "non è consulenza fiscale" in pagina | **PENDING — approvazione consulente fiscale** |
| "Robustezza verificata con test di vita accelerati" | Perché FANUC | serie-crx: "comprovata da test di vita accelerati" | Nessun dettaglio dei test | **VERIFIED (generico)** |
| "Supporto e assistenza FANUC in Italia, dalla scelta del modello all'avvio" | Perché FANUC | Annunci Google Ads (MATERIALE cliente) | Sedi, tecnici e ricambi non dichiarati in pagina | **PENDING — conferma dettagli dal cliente** |
| "Formazione CRX gratuita per il tuo team" | Perché FANUC | crx.fanuc.eu — video e-learning CRX | Verificare che sia gratuita e aperta a tutti | **PENDING — conferma gratuità** |
| FAQ: "Può lavorare senza protezioni? Dipende dalla valutazione dei rischi…" | FAQ | Norme di sicurezza applicabili (non da una pagina FANUC) | Risposta prudente, nessuna promessa | **COPY PRUDENTE — approvazione** |
| Loghi clienti (5 riquadri) | Perché FANUC | — | Nessun logo ricevuto; senza autorizzazione del cliente non pubblicabili | **BLOCCATO — in attesa di loghi e autorizzazioni** |

## Claim da NON inserire (blockers)

- "Zero rischi" / sicurezza assoluta → **VIETATO**
- "ROI garantito" → **VIETATO**
- Aliquote iperammortamento specifiche senza approvazione fiscale → **BLOCCATO** (nel wireframe non ci sono)
- Prezzi o tempi di installazione promessi → **VIETATO** (le FAQ rimandano alla valutazione del caso)
- Testimonianze clienti senza autorizzazione → **BLOCCATO** (la testimonianza Bonvicini è stata tolta da questa versione)
- Loghi clienti senza autorizzazione → **BLOCCATO**
- "Tutti i modelli CRX arrivano a 30 kg" → **FALSO** — solo CRX-30iA
- "±0,03 mm su tutti i modelli garantito" → **NON VERIFICATO** — dipende dal modello
- "Tutti i CRX sono per alimenti" → **FALSO** — solo le versioni Food
