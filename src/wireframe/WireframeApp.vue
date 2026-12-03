<template>
  <div class="wf">
    <!-- HEADER — misure fanuc.eu @1440: fascia 32px, barra 120px, logo 251×56, CTA 15/34px 16px bold -->
    <header class="wf-header">
      <div class="wf-header__strip"></div>
      <div class="wf-header__bar wf-shell">
        <img src="../assets/fanuc/fanuc-logo.svg" alt="FANUC" class="wf-header__logo" width="251" height="56" />
        <a href="#contatto" class="wf-btn wf-btn--light">Parla con un esperto</a>
      </div>
    </header>

    <main>
      <!-- 1. HERO — 100vh meno header; testo 540px a sinistra, immagine metà destra -->
      <section class="wf-hero">
        <div class="wf-hero__text">
          <p class="wf-eyebrow">Cobot FANUC CRX</p>
          <h1 class="wf-h1">Robot collaborativi CRX: il primo robot per la tua PMI</h1>
          <p class="wf-hero__lead">La semplicità di un cobot con l'affidabilità della robotica FANUC. CRX lavora accanto ai tuoi operatori, si programma a mano e funziona 8 anni senza manutenzione.*</p>
          <a href="#contatto" class="wf-btn wf-btn--light">Parla con un esperto</a>          <p class="wf-footnote">* Claim FANUC. Condizioni da verificare prima della pubblicazione.</p>
        </div>
        <div class="wf-ph wf-hero__img">IMMAGINE · cobot CRX al lavoro accanto a un operatore</div>
        <a href="#problema" class="wf-hero__down" aria-label="Scorri alla sezione successiva">↓</a>
      </section>

      <!-- Barra ancore — fanuc.eu: 76px, voci 16px, CTA a destra -->
      <nav class="wf-anchors" aria-label="Sezioni della pagina">
        <div class="wf-anchors__bar">
          <!-- Tablet/mobile: le voci si aprono in un pannello sotto la barra -->
          <button
            type="button"
            class="wf-anchors__toggle"
            :aria-expanded="navOpen"
            aria-controls="wf-anchors-list"
            @click="navOpen = !navOpen"
          >SEZIONI <span class="wf-anchors__chev" aria-hidden="true"></span></button>
          <ul id="wf-anchors-list" class="wf-anchors__list" :class="{ 'is-open': navOpen }">
            <li v-for="a in anchors" :key="a[0]"><a :href="a[1]" @click="navOpen = false">{{ a[0] }}</a></li>
          </ul>
          <a href="#contatto" class="wf-btn wf-btn--light" @click="navOpen = false">Contattaci</a>
        </div>
      </nav>

      <!-- 2. PROBLEMA PMI — componente Drupal "Ti presentiamo la serie CRX": video 16:9 a sinistra con play 60px, testo a destra (pad 40px, H 32/40, testo 20/28) -->
      <section id="problema" class="wf-module wf-shell">
        <div class="wf-media-text">
          <div class="wf-ph wf-media-text__media">
            VIDEO · presentazione serie CRX
            <span class="wf-play" aria-hidden="true">▶</span>
          </div>
          <div class="wf-media-text__text">
            <h2 class="wf-h3">Automatizzare una PMI non deve essere complicato</h2>
            <ul class="wf-points">
              <li v-for="p in problems" :key="p.t"><strong>{{ p.t }}.</strong> {{ p.c }}</li>
            </ul>
            <p class="wf-body">Con CRX automatizzi un passo alla volta, partendo dal compito che ti pesa di più.</p>
          </div>
        </div>
      </section>

      <!-- 3. 8 BENEFIT — componente Drupal "Vantaggi per la tua azienda": carosello, card 384px (passo 410), media 172px, titolo 28/39.2 centrato, freccia 40px -->
      <section id="vantaggi" class="wf-module wf-shell wf-carousel">
        <h2 class="wf-h2 wf-h2--carousel">Non tutti i cobot sono uguali: 8 motivi per scegliere CRX</h2>
        <div class="wf-carousel__viewport">
          <ul ref="track" class="wf-carousel__track" @scroll.passive="onScroll">
            <li v-for="b in benefits" :key="b.t" class="wf-vcard">
              <span class="wf-ph wf-ph--img wf-vcard__media">IMMAGINE<br>{{ b.v }}</span>
              <h3 class="wf-h4">{{ b.t }}</h3>
              <p class="wf-vcard__text">{{ b.c }}</p>
            </li>
          </ul>
          <!-- Frecce come nel carosello Drupal di fanuc.eu: "Precedente" solo dopo aver avanzato, "Avanti" finché ci sono card -->
          <button v-show="page > 0" type="button" class="wf-carousel__arrow wf-carousel__arrow--prev" aria-label="Precedente" @click="slide(-1)">
            <svg width="20" height="13" viewBox="0 0 20 13" fill="none" aria-hidden="true"><path d="M.5.8 10 11.6 19.5.8" stroke="currentColor" stroke-width="1.5"/></svg>
          </button>
          <button v-show="page < pages - 1" type="button" class="wf-carousel__arrow" aria-label="Avanti" @click="slide(1)">
            <svg width="20" height="13" viewBox="0 0 20 13" fill="none" aria-hidden="true"><path d="M.5.8 10 11.6 19.5.8" stroke="currentColor" stroke-width="1.5"/></svg>
          </button>
        </div>
        <!-- Barra di avanzamento a segmenti: attivo 6px, inattivi 2px -->
        <div class="wf-carousel__dots">
          <button v-for="n in pages" :key="n" type="button" class="wf-carousel__dot" :class="{ 'is-active': n - 1 === page }" :aria-label="`Vai alla slide ${n}`" :aria-current="n - 1 === page" @click="goTo(n - 1)"></button>
        </div>
      </section>

      <!-- 4. APPLICAZIONI — componente Drupal griglia applicazioni: 3 colonne, tessere 379×112, gap 32px, immagine 120×80, etichetta 16/22 bold -->
      <section id="applicazioni" class="wf-module wf-shell">
        <h2 class="wf-h2">Cobot per handling, saldatura e pallettizzazione</h2>
        <p class="wf-body wf-intro">Carico e scarico CNC, saldatura, pallettizzazione a fine linea: CRX lavora nei settori dove servono flessibilità e piccoli lotti.</p>
        <ul class="wf-tiles">
          <li v-for="a in apps" :key="a.t" class="wf-tile">
            <span class="wf-ph wf-tile__img">IMG</span>
            <span class="wf-tile__label">{{ a.t }}</span>
          </li>
        </ul>
      </section>

      <!-- 5. IPERAMMORTAMENTO — banner della home fanuc.eu a tutta larghezza (1425×960): immagine al vivo, pannello scuro 713px sulla metà destra con opacity .8, testo a 96px dal bordo del pannello -->
      <section id="incentivi" class="wf-module">
        <div class="wf-banner">
        <div class="wf-ph wf-banner__img">IMMAGINE · CRX in linea interconnessa</div>
        <div class="wf-banner__panel">
          <div class="wf-banner__text">
            <h2 class="wf-h2">Iperammortamento 2026: CRX può rientrarci</h2>
            <p class="wf-body"><strong>Cos'è.</strong> Un incentivo fiscale che aumenta il valore ammortizzabile dei beni strumentali per l'industria digitale.</p>
            <p class="wf-body"><strong>Perché CRX.</strong> I robot collaborativi sono tra i prodotti FANUC indicati per l'incentivo.</p>
            <p class="wf-body"><strong>Cosa serve:</strong> scegliere il modello con un esperto, verificare i requisiti con il consulente fiscale, collegare il robot ai sistemi aziendali.</p>
            <a href="#contatto" class="wf-btn wf-btn--light">Scopri se la tua azienda può accedere</a>
            <p class="wf-footnote">Aliquote e requisiti da verificare sulla normativa in vigore prima della pubblicazione. Non è consulenza fiscale.</p>
          </div>
        </div>
        </div>
      </section>

      <!-- 6. PERCHÉ FANUC — pagina "Costruisci il tuo futuro con FANUC": titolo 56/66, sottotitolo 28/39 (mb 64), filetto 186×1 scuro -->
      <section id="perche-fanuc" class="wf-module wf-shell wf-center">
        <h2 class="wf-center__title">Affidabilità FANUC, assistenza in Italia</h2>
        <p class="wf-lead wf-center__text">Robustezza verificata con test di vita accelerati, supporto e assistenza FANUC in Italia dalla scelta del modello all'avvio, formazione CRX gratuita per il tuo team.</p>
        <span class="wf-center__rule" aria-hidden="true"></span>
        <ul class="wf-logos" aria-label="Loghi clienti">
          <li v-for="n in 5" :key="n" class="wf-ph">LOGO CLIENTE</li>
        </ul>
      </section>

      <!-- 7a. FAQ -->
      <section id="faq" class="wf-module wf-shell">
        <h2 class="wf-h2">Domande frequenti</h2>
        <details v-for="f in faq" :key="f.q" class="wf-faq">
          <summary class="wf-h4">{{ f.q }}</summary>
          <p class="wf-body">{{ f.a }}</p>
        </details>
      </section>

      <!-- 7b. FORM — componente Drupal "Contattaci": 2 colonne 563px, campi 60px con etichetta sul bordo, select, prefisso telefono, textarea -->
      <section id="contatto" class="wf-form-section">
        <div class="wf-shell">
          <h2 class="wf-h2 wf-h2--form">Parla con un esperto</h2>
          <p class="wf-form__intro">Lasciati consigliare sulla soluzione CRX più adatta alla tua produzione.</p>
          <form class="wf-form" @submit.prevent>
            <div class="wf-form__col">
              <p class="wf-form__group">Informazioni personali</p>
              <div class="wf-field"><label for="f-nome">Nome *</label><input id="f-nome" required /></div>
              <div class="wf-field"><label for="f-cognome">Cognome *</label><input id="f-cognome" required /></div>
              <div class="wf-field"><label for="f-email">E-mail *</label><input id="f-email" type="email" required /></div>
              <div class="wf-field"><label for="f-paese">Paese *</label>
                <select id="f-paese" required><option>Italia</option></select>
              </div>
              <!-- Telefono con selettore del prefisso e bandiera (come fanuc.eu). La bandiera è decorativa: in Drupal il widget la cambia con il paese -->
              <div class="wf-field wf-field--tel"><label for="f-tel">Numero di telefono *</label>
                <span class="wf-flag" aria-hidden="true"></span>
                <select class="wf-dial" id="f-prefisso" name="prefisso" aria-label="Prefisso internazionale">
                  <option value="+39" selected>+39</option>
                  <option value="+49">+49</option>
                  <option value="+33">+33</option>
                  <option value="+34">+34</option>
                  <option value="+41">+41</option>
                  <option value="+43">+43</option>
                </select>
                <input id="f-tel" type="tel" required />
              </div>
            </div>
            <div class="wf-form__col">
              <p class="wf-form__group">Informazioni commerciali</p>
              <div class="wf-field"><label for="f-richiesta">Seleziona la tua richiesta *</label>
                <select id="f-richiesta" required>
                  <option value="">—</option>
                  <option>Valutare CRX per la mia produzione</option>
                  <option>Richiedere un preventivo</option>
                  <option>Iperammortamento 2026</option>
                  <option>Vedere una demo</option>
                </select>
              </div>
              <div class="wf-field"><label for="f-azienda">Azienda *</label><input id="f-azienda" required /></div>
              <div class="wf-field"><label for="f-titolo">Titolo</label><input id="f-titolo" /></div>
              <div class="wf-field"><label for="f-interesse">Specificare il proprio interesse *</label><textarea id="f-interesse" rows="4" required></textarea></div>
              <p class="wf-form__req">*Campi obbligatori</p>
              <label class="wf-check"><input type="checkbox" required /> <span>Accetto la <a href="https://www.fanuc.eu/it-it/informativa-sulla-privacy-e-sui-cookie" target="_blank" rel="noopener noreferrer">PRIVACY E COOKIE POLICY</a> *</span></label>
              <label class="wf-check"><input type="checkbox" /> <span>Sono interessato a ricevere aggiornamenti da FANUC sull'automazione di fabbrica. Autorizzo FANUC a inviarmi e-mail pertinenti al mio interesse.</span></label>
              <button class="wf-btn wf-btn--dark">Invia</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- FOOTER — fanuc.eu: padding 60/16, colonne in linea (margine 20px), titoli 12px, link 14px bold -->
    <footer class="wf-footer">
      <div class="wf-shell">
        <div class="wf-footer__cols">
          <div v-for="col in footerCols" :key="col.t" class="wf-footer__col">
            <p class="wf-footer__title">{{ col.t }}</p>
            <ul>
              <li v-for="l in col.l" :key="l[0]"><a :href="l[1]">{{ l[0] }}</a></li>
            </ul>
          </div>
        </div>
        <div class="wf-footer__social">
          <span>TROVACI SU:</span>
          <a v-for="s in social" :key="s[0]" :href="s[1]" target="_blank" rel="noopener noreferrer" :aria-label="s[0]">{{ s[0][0] }}</a>
        </div>
        <ul class="wf-footer__legal">
          <!-- Pagine legali obbligatorie: si aprono in una nuova scheda, la landing resta aperta. "Contattaci" porta al form. -->
          <li v-for="l in legal" :key="l[0]">
            <a v-if="l[1].startsWith('#')" :href="l[1]">{{ l[0] }}</a>
            <a v-else :href="`https://www.fanuc.eu/it-it/${l[1]}`" target="_blank" rel="noopener noreferrer">{{ l[0] }}</a>
          </li>
        </ul>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const navOpen = ref(false)

// Carosello vantaggi: passo = una card (384px + 26px di gap; su mobile 286 + 16)
const track = ref<HTMLElement | null>(null)
const page = ref(0)
const pages = ref(1)
function step() {
  const el = track.value
  const card = el?.firstElementChild as HTMLElement | null
  if (!el || !card) return 410
  return card.offsetWidth + parseFloat(getComputedStyle(el).columnGap || '0')
}
function measure() {
  const el = track.value
  if (!el) return
  pages.value = Math.max(1, Math.ceil((el.scrollWidth - el.clientWidth) / step() - 0.05) + 1)
  onScroll()
}
function onScroll() {
  const el = track.value
  if (!el) return
  const atEnd = el.scrollLeft + el.clientWidth >= el.scrollWidth - 2
  page.value = atEnd ? pages.value - 1 : Math.round(el.scrollLeft / step())
}
function goTo(i: number) {
  track.value?.scrollTo({ left: i * step(), behavior: 'smooth' })
}
function slide(dir: number) {
  goTo(Math.min(pages.value - 1, Math.max(0, page.value + dir)))
}
onMounted(() => { measure(); window.addEventListener('resize', measure) })
onUnmounted(() => window.removeEventListener('resize', measure))
const anchors = [
  ['VANTAGGI', '#vantaggi'],
  ['APPLICAZIONI', '#applicazioni'],
  ['IPERAMMORTAMENTO', '#incentivi'],
  ['FAQ', '#faq'],
]

// Copy: PROPOSTA. Fatti tecnici da fanuc.eu/it-it/serie-crx (RICERCA).
// Keyword e spunti dal file Google Ads nov26-mar27 (MATERIALE): vedi docs/02-research/keyword-landing-crx.md
const problems = [
  { t: 'Mancano persone', c: 'Trovare e tenere operatori è sempre più difficile.' },
  { t: 'Compiti ripetitivi', c: 'Carichi manuali, carico e scarico CNC e pallettizzazione tolgono tempo al lavoro che conta.' },
  { t: 'Paura della complessità', c: 'Temi che un robot sia difficile da programmare, o poco adatto ai piccoli lotti.' },
]

const benefits = [
  { t: 'Fino a 30 kg', c: 'Sei modelli da 3 a 30 kg di carico, sbraccio fino a 1.756 mm.', v: 'CRX-30iA con carico' },
  { t: '8 anni senza manutenzione*', c: 'Progettato per 8 anni di funzionamento senza manutenzione.', v: 'CRX in linea' },
  { t: 'Ripetibilità ±0,03 mm', c: 'La stessa posizione, ciclo dopo ciclo.', v: 'presa e posizionamento' },
  { t: 'Versioni per alimenti', c: 'Modelli Food con lubrificante NSF-H1 idoneo al contatto alimentare.', v: 'CRX Food' },
  { t: 'Sensori di forza di serie', c: 'Il robot sente il contatto, senza hardware o software aggiuntivi.', v: 'contatto e arresto' },
  { t: 'Setup rapido 200-240 V', c: 'Nessuna superficie speciale: il controllore va su una presa standard.', v: 'installazione' },
  { t: 'Programmazione drag & drop', c: 'Guidi il braccio a mano e salvi le posizioni sul tablet.', v: 'tablet teach pendant' },
  { t: 'EOAT facili da collegare', c: 'Pinze, accessori e plug-in approvati FANUC, pronti da integrare.', v: 'pinza Schmalz' },
]

// Settori e applicazioni da fanuc.eu/it-it/serie-crx (RICERCA)
const apps = [
  { t: 'Metalmeccanica' },
  { t: 'Food & Beverage' },
  { t: 'Logistica e packaging' },
  { t: 'Elettronica' },
  { t: 'Automotive' },
  { t: 'Medicale' },
]

const faq = [
  { q: 'Serve saper programmare?', a: 'No. Guidi il braccio a mano e componi i cicli sul tablet con il drag & drop.' },
  { q: 'Un cobot conviene anche per piccoli lotti?', a: 'Può esserlo: con la guida manuale e il drag & drop riprogrammi CRX quando cambi pezzo. Valutiamo insieme il tuo caso.' },
  { q: 'Quale modello mi serve?', a: 'Dipende da carico, sbraccio e ciclo. Lo scegliamo insieme.' },
  { q: 'Può lavorare senza protezioni?', a: 'Dipende dalla valutazione dei rischi della tua applicazione, che va sempre fatta.' },
  { q: 'Quanto ci vuole per installarlo?', a: 'Dipende dal processo. Ti diamo una stima dopo aver visto la tua applicazione.' },
  { q: 'Quanto costa un robot collaborativo?', a: 'Dipende da modello, accessori e applicazione. Ti prepariamo un preventivo su misura.' },
  { q: 'Posso usare l\'iperammortamento?', a: 'Può rientrare se bene e investimento rispettano i requisiti di legge.' },
]

const E = 'https://www.fanuc.eu/it-it/'
// Footer: stessa struttura di fanuc.eu, ma le colonne portano alle sezioni della landing (nessuna uscita).
const footerCols = [
  { t: 'SERIE CRX', l: [['LE SFIDE DELLE PMI', '#problema'], ['8 VANTAGGI', '#vantaggi']] },
  { t: 'SOLUZIONI', l: [['APPLICAZIONI PER SETTORE', '#applicazioni']] },
  { t: 'INCENTIVI', l: [['IPERAMMORTAMENTO 2026', '#incentivi']] },
  { t: 'SUPPORTO', l: [['PERCHÉ FANUC', '#perche-fanuc'], ['DOMANDE FREQUENTI', '#faq']] },
  { t: 'CONTATTI', l: [['PARLA CON UN ESPERTO', '#contatto']] },
]
const social = [
  ['Facebook', 'https://www.facebook.com/FanucEurope/'],
  ['YouTube', 'https://www.youtube.com/@FANUCEurope'],
  ['LinkedIn', 'https://www.linkedin.com/company/fanuc-europe/'],
]
const legal = [
  ['CONDIZIONI DI UTILIZZO', 'condizioni-di-utilizzo'],
  ['INFORMATIVA SULLA PRIVACY E SUI COOKIE', 'informativa-sulla-privacy-e-sui-cookie'],
  ['TERMINI E CONDIZIONI DI ACQUISTO', 'termini-e-condizioni-di-fanuc'],
  ['CANALI PER LA SEGNALAZIONE DELLA CONFORMITÀ', 'canali-di-segnalazione-della-conformita-fanuc'],
  ['NOTE LEGALI', 'note-legali'],
  ['CONTATTACI', '#contatto'],
]
</script>

<style>
/* Wireframe in scala di grigi. Misure rilevate su fanuc.eu a 1440px (contenuto 1185px, margini 120px). */
.wf {
  --ink: #262626;      /* al posto del blu-nero #06161F */
  --accent: #bfbfbf;   /* al posto del giallo */
  --line: #cccccc;
  --band: #f2f2f2;
  --ph: #d9d9d9;
  --strip: 32px;       /* header fanuc.eu @1440: fascia 32 + barra 120, logo 251×56 */
  --bar: 120px;
  --logo-w: 251px;
  --logo-h: 56px;
  --hero-pad: clamp(16px, 4vh, 48px);
  --pad-box: 70px;     /* padding unico dei contenitori con fondo (form, pannello banner): da fanuc.eu, sezione form */
  --mute: #737373;
  font-family: Arial, sans-serif;
  font-weight: 400;
  color: var(--ink);
  background: #fff;
}
.wf *, .wf *::before, .wf *::after { box-sizing: border-box; margin: 0; padding: 0; }
.wf ul, .wf ol { list-style: none; }
body { margin: 0; }
.wf-shell { padding-inline: 120px; }

/* Tipografia (desktop) */
.wf-eyebrow { font-size: 14px; line-height: 20px; font-weight: 700; text-transform: uppercase; margin-bottom: 24px; }
.wf-h1 { font-size: 56px; line-height: 66px; font-weight: 700; margin-bottom: 32px; }
.wf-h2 { font-size: 42px; line-height: 52px; font-weight: 700; margin-bottom: 32px; }
.wf-h3 { font-size: 32px; line-height: 40px; font-weight: 700; margin-bottom: 16px; }
.wf-h4 { font-size: 28px; line-height: 39.2px; font-weight: 400; margin: 20px 0 12px; }
.wf-body { font-size: 20px; line-height: 28px; }
.wf-body + .wf-body { margin-top: 12px; }
.wf-lead { font-size: 28px; line-height: 39.2px; }
.wf-footnote { font-size: 12px; line-height: 16px; color: var(--mute); margin-top: 16px; }
.wf-link { font-size: 16px; font-weight: 700; color: var(--ink); }

/* Pulsanti — 15/34px, 16/22 bold maiuscolo */
.wf-btn { display: inline-block; padding: 15px 34px; font: 700 16px/22px Arial, sans-serif; text-transform: uppercase; text-decoration: none; border: 1px solid transparent; cursor: pointer; }
.wf-btn--light { background: var(--accent); color: var(--ink); }
.wf-btn--dark { background: var(--ink); color: #fff; }

/* Placeholder */
.wf-ph { display: flex; align-items: center; justify-content: center; text-align: center; padding: 12px; background: var(--ph); color: var(--mute); font-size: 13px; line-height: 18px; }

/* Header */
.wf-header { position: relative; z-index: 10; background: #fff; }
.wf-header__strip { height: var(--strip); background: var(--accent); }
/* CTA allineata alla fonte: termina a 74px dal bordo (riga fanuc.eu: padding 48 + 26) */
.wf-header__bar { height: var(--bar); display: flex; align-items: center; justify-content: space-between; padding-right: 74px; }
.wf-header__logo { width: var(--logo-w); height: var(--logo-h); object-fit: contain; object-position: left center; filter: grayscale(1) brightness(.35); }

/* 1. Hero — 747px a 1440×900 */
/* Hero fluida (zoom del browser / schermi bassi): altezza = viewport meno header, testi e immagine
   scalano anche sull'altezza, così titolo, testo, CTA e immagine restano nella viewport e allineati.
   A 1440×900 i valori coincidono con quelli rilevati su fanuc.eu (H1 56/66, lead 28/39.2, immagine 476px). */
.wf-hero { position: relative; display: grid; grid-template-columns: 1fr 1fr; align-items: center; min-height: calc(100svh - var(--strip) - var(--bar)); padding-block: var(--hero-pad); margin-bottom: 84px; }
.wf-hero__text { padding-left: 120px; padding-right: 52px; }
.wf-hero .wf-eyebrow { margin-bottom: clamp(12px, 2.7vh, 24px); }
.wf-hero .wf-h1 { font-size: clamp(28px, min(3.9vw, 6.2vh), 56px); line-height: 1.18; margin-bottom: clamp(16px, 3.6vh, 32px); }
/* Titoli e testi occupano tutta la colonna fino ai margini (istruzione Sara 2026-11-30) */
.wf-hero__lead { font-size: clamp(15px, min(1.95vw, 3.1vh), 28px); line-height: 1.4; margin-bottom: clamp(16px, 3.6vh, 32px); }
.wf-hero__img { align-self: center; height: min(476px, calc(100svh - var(--strip) - var(--bar) - 2 * var(--hero-pad))); }
.wf-hero__down { position: absolute; left: 50%; bottom: 31px; transform: translateX(-50%); width: 40px; height: 40px; border-radius: 50%; background: var(--accent); color: var(--ink); display: flex; align-items: center; justify-content: center; text-decoration: none; font-weight: 700; }

/* Barra ancore — 76px */
.wf-anchors { position: sticky; top: 0; z-index: 9; margin-bottom: 84px; }
/* Fondo al vivo; testo e CTA restano dove erano: 120px di margine pagina + 20px (sinistra) / +2px (destra) */
.wf-anchors__bar { height: 76px; background: var(--ink); display: flex; align-items: center; gap: 44px; padding: 0 122px 0 140px; }
.wf-anchors__list { display: flex; gap: 44px; }
.wf-anchors__list a { color: #fff; font-size: 16px; line-height: 24px; text-decoration: none; white-space: nowrap; }
.wf-anchors__bar .wf-btn { margin-left: auto; white-space: nowrap; }
.wf-anchors__toggle { display: none; align-items: center; gap: 10px; background: none; border: 0; color: #fff; font: 700 14px/20px Arial, sans-serif; letter-spacing: .02em; cursor: pointer; padding: 12px 0; min-height: 44px; }
.wf-anchors__chev { width: 8px; height: 8px; border-right: 2px solid #fff; border-bottom: 2px solid #fff; transform: rotate(45deg); margin-top: -4px; transition: transform .2s, margin .2s; }
.wf-anchors__toggle[aria-expanded="true"] .wf-anchors__chev { transform: rotate(-135deg); margin-top: 4px; }
.wf-anchors__bar a:focus-visible, .wf-anchors__toggle:focus-visible { outline: 2px solid #fff; outline-offset: 4px; }

/* Moduli — distanza 84px */
.wf-module { margin-bottom: 84px; }
.wf section[id], .wf figure[id] { scroll-margin-top: 108px; } /* barra ancore 76px + 32px */
.wf-after { margin-top: 32px; }

/* Griglie */
.wf-grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.wf-grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 56px 26px; }

/* 2 · Media + testo ("Ti presentiamo la serie CRX"): media 16:9 (697×392 su fanuc.eu), testo con 40px a sinistra, play 60px tondo */
.wf-media-text { display: grid; grid-template-columns: 1fr 1fr; align-items: center; }
.wf-media-text__media { position: relative; aspect-ratio: 16 / 9; }
.wf-play { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); width: 60px; height: 60px; border-radius: 50%; background: var(--accent); color: var(--ink); display: flex; align-items: center; justify-content: center; font-size: 18px; }
.wf-media-text__text { padding-left: 40px; }
.wf-points { margin-bottom: 16px; }
.wf-points li { position: relative; padding-left: 20px; font-size: 20px; line-height: 28px; margin-bottom: 12px; }
.wf-points li::before { content: ''; position: absolute; left: 0; top: 11px; width: 8px; height: 8px; background: var(--ink); }

/* 3 · Carosello ("Vantaggi per la tua azienda"): H2 mb64, card 384px passo 410 (gap 26), padding 32/20/36, media 172px, H4 28/39.2 centrato, freccia 40px */
.wf-h2--carousel { margin-bottom: 64px; }
.wf-carousel__viewport { position: relative; margin-right: -120px; }
.wf-carousel__track { display: flex; gap: 26px; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; padding-right: 120px; }
.wf-carousel__track::-webkit-scrollbar { display: none; }
.wf-vcard { flex: 0 0 384px; scroll-snap-align: start; padding: 32px 20px 36px; text-align: center; background: var(--band); }
.wf-vcard__media { width: 172px; height: 172px; margin: 0 auto; font-size: 11px; font-weight: 700; }
/* Segnaposto immagine standard del wireframe: riquadro con le due diagonali */
.wf-ph--img {
  background:
    linear-gradient(to top right, transparent calc(50% - 1px), #a6a6a6 calc(50% - 1px), #a6a6a6 calc(50% + 1px), transparent calc(50% + 1px)),
    linear-gradient(to bottom right, transparent calc(50% - 1px), #a6a6a6 calc(50% - 1px), #a6a6a6 calc(50% + 1px), transparent calc(50% + 1px)),
    var(--ph);
}
.wf-vcard__media { text-shadow: 0 0 4px var(--ph), 0 0 4px var(--ph); }
.wf-vcard .wf-h4 { margin: 20px 0; }
.wf-vcard__text { font-size: 16px; line-height: 24px; }
/* Frecce Drupal: cerchio 40px a cavallo del bordo del contenuto, centrate sull'altezza delle card, chevron 20×13 */
.wf-carousel__arrow { position: absolute; top: 50%; right: 100px; transform: translateY(-50%); width: 40px; height: 40px; padding: 0; border-radius: 50%; border: 0; background: var(--accent); color: var(--ink); display: flex; align-items: center; justify-content: center; cursor: pointer; }
.wf-carousel__arrow svg { transform: rotate(-90deg); }
.wf-carousel__arrow--prev { right: auto; left: -20px; }
.wf-carousel__arrow--prev svg { transform: rotate(90deg); }
.wf-carousel__arrow:focus-visible, .wf-carousel__dot:focus-visible { outline: 2px solid var(--ink); outline-offset: 3px; }
/* Barra a segmenti: 64px sotto le card, segmenti 230px, attivo 6px, inattivi 2px */
.wf-carousel__dots { display: flex; justify-content: center; align-items: center; margin-top: 64px; }
.wf-carousel__dot { flex: 0 1 230px; height: 14px; padding: 0; border: 0; background: none; cursor: pointer; position: relative; }
.wf-carousel__dot::before { content: ''; position: absolute; left: 0; right: 0; top: 50%; height: 2px; transform: translateY(-50%); background: var(--line); border-radius: 100px; }
.wf-carousel__dot.is-active::before { height: 6px; background: var(--ink); }

/* 4 · Griglia applicazioni: 3 colonne, tessere 379×112, gap 32px, padding 0 16 0 15, immagine 120×80, etichetta 16/22 bold maiuscola, angolo tagliato */
.wf-intro { margin: -16px 0 32px; }
.wf-tiles { display: grid; grid-template-columns: repeat(3, 1fr); gap: 32px; }
.wf-tile { display: flex; align-items: center; height: 112px; padding: 0 16px 0 15px; background: var(--accent); clip-path: polygon(0 0, calc(100% - 24px) 0, 100% 24px, 100% 100%, 0 100%); }
.wf-tile__img { flex: 0 0 120px; height: 80px; padding: 0; font-size: 11px; background: #a6a6a6; color: #fff; }
.wf-tile__label { margin-left: 16px; font-size: 16px; line-height: 22px; font-weight: 700; text-transform: uppercase; }

/* 5 · Banner della home fanuc.eu @1440: a tutta larghezza (1425×960), pannello #06161F di 713px (metà destra) con opacity .8,
   testo a 96px dal bordo del pannello, largo ~475px. L'opacità è su un livello a parte, il testo resta pieno. */
.wf-banner { position: relative; display: grid; grid-template-columns: 1fr 1fr; min-height: 960px; }
/* Segnaposto immagine "a croce" esteso sotto il pannello: le diagonali si vedono attraverso l'opacità .8 */
.wf-banner__img {
  grid-column: 1 / -1; grid-row: 1; height: 100%; padding-right: 50%;
  background:
    linear-gradient(to top right, transparent calc(50% - 1.5px), #8c8c8c calc(50% - 1.5px), #8c8c8c calc(50% + 1.5px), transparent calc(50% + 1.5px)),
    linear-gradient(to bottom right, transparent calc(50% - 1.5px), #8c8c8c calc(50% - 1.5px), #8c8c8c calc(50% + 1.5px), transparent calc(50% + 1.5px)),
    var(--ph);
}
.wf-banner__panel { position: relative; grid-column: 2; grid-row: 1; color: #fff; display: flex; align-items: center; padding: var(--pad-box) 142px var(--pad-box) 96px; }
.wf-banner__panel::before { content: ''; position: absolute; inset: 0; background: var(--ink); opacity: .8; }
.wf-banner__text { position: relative; }
.wf-banner__text { width: 100%; }
.wf-banner .wf-h2 { margin-bottom: 16px; }
.wf-banner .wf-btn { margin-top: 16px; }
.wf-banner .wf-footnote { color: #bfbfbf; }

/* 6 · Blocco centrato ("Costruisci il tuo futuro con FANUC") */
/* Misure della pagina "Costruisci il tuo futuro con FANUC": titolo 56/66 bold (mb 32), sottotitolo 28/39 (mb 64), filetto 186×1 scuro */
.wf-center { text-align: center; }
.wf-center__title { font-size: 56px; line-height: 66px; font-weight: 700; margin-bottom: 32px; }
.wf-center__text { margin-bottom: 64px; }
.wf-center__rule { display: block; width: 186px; height: 1px; background: var(--ink); margin: 0 auto; }
.wf-logos { display: grid; grid-template-columns: repeat(5, 1fr); gap: 16px; margin-top: 64px; }
.wf-logos li { height: 80px; font-size: 11px; }

/* FAQ */
.wf-faq { border-bottom: 1px solid var(--line); }
.wf-faq summary { list-style: none; cursor: pointer; display: flex; justify-content: space-between; align-items: center; margin: 0; padding: 20px 0; }
.wf-faq summary::-webkit-details-marker { display: none; }
.wf-faq summary::after { content: '+'; font-size: 28px; }
.wf-faq[open] summary::after { content: '–'; }
.wf-faq .wf-body { padding-bottom: 24px; }

/* Form — sezione 70px sopra, H2 42/52 mb32, intro 18/25.2, gruppi 22/30 mb32, colonne 563 (gap 5%), campi 60px, passo 107px */
.wf-form-section { background: var(--band); padding: var(--pad-box) 0; }
.wf-form__intro { font-size: 18px; line-height: 25.2px; margin-bottom: 32px; }
.wf-form { display: flex; gap: 5%; }
.wf-form__col { flex: 1; display: flex; flex-direction: column; }
.wf-form__group { font-size: 22px; line-height: 30px; margin-bottom: 32px; }
.wf-field { position: relative; margin-bottom: 47px; }
.wf-field label { position: absolute; top: -14px; left: 25px; background: var(--band); padding: 0 8px; font-size: 12px; line-height: 16px; font-weight: 500; letter-spacing: .5px; }
.wf-field input, .wf-field select, .wf-field textarea { display: block; width: 100%; height: 60px; background: #fff; border: 1px solid var(--line); padding: 0 0 0 33px; font: 500 16px/20px Arial, sans-serif; color: var(--ink); border-radius: 0; }
.wf-field textarea { height: 199px; padding: 18px 16px 0 33px; resize: vertical; }
/* Menu a tendina: freccia propria a 24px dal bordo destro (prima quella del browser stava attaccata al bordo) */
.wf-field select {
  appearance: none; -webkit-appearance: none; cursor: pointer; padding-right: 64px;
  background: #fff url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='14' height='9' viewBox='0 0 20 13' fill='none'%3E%3Cpath d='M.5.8 10 11.6 19.5.8' stroke='%23262626' stroke-width='2'/%3E%3C/svg%3E") no-repeat right 24px center;
}
.wf-field input:focus, .wf-field select:focus, .wf-field textarea:focus { outline: 2px solid var(--ink); outline-offset: -2px; }
.wf-field label { z-index: 1; }
/* Telefono: bandiera decorativa (grigi, wireframe) + selettore del prefisso dentro il campo; il testo inizia a 132px (fanuc.eu: 70px con il solo widget) */
.wf-field--tel { position: relative; }
.wf-flag { position: absolute; left: 20px; top: 50%; width: 24px; height: 16px; transform: translateY(-50%); z-index: 2; pointer-events: none; outline: 1px solid var(--line);
  background: linear-gradient(to right, #8c8c8c 0 33.4%, #fff 33.4% 66.7%, #404040 66.7%); }
.wf-field .wf-dial { position: absolute; left: 0; top: 0; z-index: 1; width: 120px; border: 0; padding: 0 40px 0 50px;
  background: transparent url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 20 13' fill='none'%3E%3Cpath d='M.5.8 10 11.6 19.5.8' stroke='%23262626' stroke-width='2'/%3E%3C/svg%3E") no-repeat right 14px center; }
.wf-field--tel input { padding-left: 132px; }
.wf-form__req { font-size: 12px; line-height: 16px; margin: -31px 0 24px; }
.wf-check { display: flex; gap: 12px; align-items: flex-start; font-size: 16px; line-height: 24px; margin-bottom: 24px; }
.wf-check input { width: 18px; height: 18px; margin-top: 3px; accent-color: var(--ink); flex-shrink: 0; }
.wf-check a { color: var(--ink); font-weight: 700; text-decoration: none; }
.wf-form .wf-btn--dark { align-self: flex-start; margin-top: 8px; }

/* Footer — padding 60/16, colonne in linea, titoli 12px mb24, link 14/26 bold con 12px tra le voci */
.wf-footer { background: var(--ink); color: #fff; padding: 60px 0 16px; }
.wf-footer a { color: #fff; text-decoration: none; }
.wf-footer__cols { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 32px 20px; }
.wf-footer__title { font-size: 12px; line-height: 16px; margin-bottom: 24px; }
.wf-footer__col li { font-size: 14px; line-height: 26px; font-weight: 700; margin-bottom: 12px; }
.wf-footer__social { display: flex; justify-content: center; align-items: center; gap: 8px; padding: 16px 0 12px; margin: 56px 0 16px; font-size: 12px; line-height: 16px; }
.wf-footer__social span { margin-right: 10px; }
.wf-footer__social a { width: 30px; height: 30px; border-radius: 50%; background: #fff; color: var(--ink); display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 700; }
.wf-footer__legal { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 8px 24px; border-top: 1px solid #fff; padding-top: 16px; }
.wf-footer__legal a { font-size: 12px; line-height: 16px; font-weight: 500; }

/* Laptop */
@media (max-width: 1200px) {
  .wf-shell { padding-inline: 48px; }
  .wf-hero__text { padding-left: 48px; }
  .wf-anchors__bar { padding: 0 50px 0 68px; }
  .wf-carousel__viewport { margin-right: -48px; }
  .wf-carousel__track { padding-right: 48px; }
  .wf-carousel__arrow { right: 28px; }
  .wf-banner__panel { padding: var(--pad-box) 48px; }
  .wf-center__title { font-size: 44px; line-height: 52px; }
}
/* Tablet */
@media (max-width: 1023px) {
  .wf-tiles { grid-template-columns: repeat(2, 1fr); gap: 24px; }
  .wf-media-text { grid-template-columns: 1fr; gap: 32px; }
  .wf-media-text__text { padding-left: 0; }
  .wf-banner { grid-template-columns: 1fr; min-height: 0; }
  .wf-banner__panel::before { opacity: 1; } /* impilato: il pannello non è più sopra l'immagine */
  .wf-banner__img { grid-column: 1; height: 360px; padding-right: 0; }
  .wf-center__title { font-size: 40px; line-height: 48px; }
  .wf-banner__panel { grid-column: 1; grid-row: 2; }
  /* Menu ancore tablet/mobile: pulsante SEZIONI + pannello a tendina, CTA sempre visibile */
  .wf-anchors__bar { position: relative; gap: 16px; }
  .wf-anchors__toggle { display: inline-flex; }
  .wf-anchors__list { display: none; position: absolute; top: 100%; left: 0; right: 0; flex-direction: column; gap: 0; background: var(--ink); border-top: 1px solid #595959; padding: 8px 0 16px; }
  .wf-anchors__list.is-open { display: flex; }
  .wf-anchors__list a { display: block; padding: 14px 68px; font-size: 16px; }
  .wf-lead { font-size: 22px; line-height: 30.8px; }
  .wf-hero__text { padding-right: 32px; }
}
/* Schermi bassi (zoom 125%+ su laptop): header compatto, freccia di scorrimento nascosta */
@media (max-height: 760px) and (min-width: 768px) {
  .wf { --strip: 16px; --bar: 88px; --logo-w: 188px; --logo-h: 42px; }
  .wf-hero__down { display: none; }
}
/* Mobile — fanuc.eu @375: margini 16px, H1 32/40, lead 22/30.8, H3 22/30, testo 18/25.2, logo 127×32 */
@media (max-width: 767px) {
  .wf-shell { padding-inline: 16px; }
  .wf { --strip: 16px; --bar: 72px; --logo-w: 127px; --logo-h: 32px; }
  /* Header mobile come fanuc.eu: logo, poi CTA a tutta larghezza sotto (logo a y+17, CTA a 11px dal logo) */
  .wf-header__bar { flex-direction: column; align-items: flex-start; justify-content: flex-start; height: auto; gap: 11px; padding: 17px 16px 16px; }
  .wf-header .wf-btn { width: 100%; text-align: center; padding: 10.432px 24px; font-size: 14px; line-height: 20px; }
  .wf-center__title { font-size: 32px; line-height: 40px; margin-bottom: 24px; }
  .wf-center__text { margin-bottom: 32px; }
  .wf-logos { margin-top: 32px; }
  .wf-hero { grid-template-columns: 1fr; min-height: 0; padding-block: 0; }
  .wf-hero__img { order: -1; height: auto; aspect-ratio: 375 / 246; }
  .wf-hero .wf-h1 { font-size: 32px; line-height: 40px; margin-bottom: 32px; }
  .wf-hero__lead { font-size: 22px; line-height: 30.8px; margin-bottom: 32px; }
  .wf-hero .wf-eyebrow { margin-bottom: 24px; }
  .wf-hero__text { padding: 32px 16px 0; max-width: none; }
  .wf-hero__text .wf-btn { display: block; text-align: center; }  .wf-hero__down { display: none; }
  .wf-h1 { font-size: 32px; line-height: 40px; }
  .wf-h2 { font-size: 28px; line-height: 36px; margin-bottom: 24px; }
  .wf-h3 { font-size: 22px; line-height: 30px; font-weight: 500; }
  .wf-h4 { font-size: 22px; line-height: 30.8px; }
  .wf-body, .wf-points li { font-size: 18px; line-height: 25.2px; }
  .wf-hero__lead, .wf-lead { font-size: 22px; line-height: 30.8px; }
  .wf-module, .wf-hero, .wf-anchors { margin-bottom: 56px; }
  .wf-anchors__bar { height: 56px; padding: 0 16px; }
  .wf-anchors__list a { padding: 14px 16px; }
  .wf-anchors__bar .wf-btn { padding: 10px 16px; font-size: 14px; line-height: 20px; }
  .wf-media-text { margin-inline: -16px; }
  .wf-media-text__text { padding: 0 16px; }
  .wf-h2--carousel { margin-bottom: 32px; }
  .wf-carousel__viewport { margin-right: -16px; }
  .wf-carousel__track { padding-right: 16px; gap: 16px; }
  .wf-vcard { flex-basis: 286px; }
  .wf-carousel__arrow { display: none; }
  .wf-tiles { grid-template-columns: 1fr; gap: 16px; }
  .wf-tile { height: 96px; }
  .wf-tile__img { flex-basis: 96px; height: 64px; }
  .wf-banner__img { height: 246px; }
  .wf { --pad-box: 56px; }
  .wf-flag { left: 16px; }
  .wf-banner__panel { padding: var(--pad-box) 16px; }
  .wf-banner .wf-btn { display: block; text-align: center; }
  .wf-form__req { margin-top: -24px; }
  .wf-logos { grid-template-columns: repeat(2, 1fr); }
  .wf-form { flex-direction: column; gap: 16px; }
  .wf-footer { padding: 60px 0 88px; }
  .wf-footer__cols { flex-direction: column; }
  .wf-footer__legal { justify-content: flex-start; }
}
</style>
