---
layout: post
title: "E se il tempo non andasse dritto?"
author: "Simone Strizzolo"
categories: nerd
tags: [nerd, matematica, tenet]
image: tenet.png
---

Ho sempre apprezzato Tenet e il suo modo di applicare le inversioni temporali: recentemente ho visto un video YouTube, [4D Animations](https://www.youtube.com/watch?v=7iXkP3jI3YE), in cui l'autore cerca di ricrearne la fisica. Ho voluto provare quindi a farlo anch'io! Purtroppo non ho un PC abbastanza potente da creare immagini 3D, quindi mi sono accontentato del mondo 2D. Nota 1: idee ed equazioni mie, grafici di Claude. Nota 2: viva la matematica e il suo modo di trascendere la vita!

Supponiamo di avere una **circonferenza che trasla attorno all'origine degli assi** senza ruotare su se stessa. Costruiamo un grafico in funzione del tempo $t$.

<!-- Il testo si modifica liberamente. Ogni <figure id="..."> è un grafico: si può spostare o togliere,
     ma l'id non va cambiato. Il codice dei grafici è in fondo al file.
     Formule: $...$ nel testo, $$...$$ su riga propria. Per le graffe usare \lbrace e \rbrace: \{ e \} Jekyll le mangia. -->

<figure class="tempo" id="f-moto">
<figcaption>Il moto è descritto dalla mappa $t \mapsto \lbrace (x, y): (x - \cos t)^2 + (y - \sin t)^2 = 1 \rbrace$. Il grafico qua sotto mostra il tempo che passa; per il momento, lasciamo in sospeso il significato dell'asse verticale.</figcaption>
</figure>

Guardiamo con attenzione **il secondo grafico**, quello del tempo: notiamo una linea verticale che si muove; **questa linea rappresenta la circonferenza nell'istante $t$**. Che succede se, invece di una linea sola, prendo un insieme di linee? Beh, otteniamo la scia del cerchio:

<figure class="tempo" id="f-scia">
<figcaption>In arancione la linea di adesso, in rosso le linee dei secondi appena passati.</figcaption>
</figure>

Fino a qui tutto ok. Ora: **cosa succede alla circonferenza quando la linea verticale si inclina o cambia forma**? Istintivamente possiamo immaginare che la circonferenza non si muova più uniformemente nel tempo, ma non sappiamo come.

<figure class="tempo" id="f-indagine">
<figcaption>Che forma prende la circonferenza in questi casi?</figcaption>
</figure>

Per rispondere dobbiamo farci una domanda importante: **cosa rappresenta quel grafico temporale?**

## Prima risposta: lo srotolamento

Una circonferenza è una curva. Se la taglio in un punto posso "srotolarla" fino a farla diventare una linea dritta:

<figure class="tempo" id="f-srotola">
<figcaption>Taglio il cerchio in alto, nel punto C, e lo raddrizzo. Lo srotolamento $s$ parte da A, che sta in $s = 0$, e segue la mappa $s \mapsto (\sin s, -\cos s)$.</figcaption>
</figure>

Se l'asse orizzontale rappresenta il tempo $t$, posso allora usare quello verticale per rappresentare lo srotolamento $s$.

<figure class="tempo" id="f-s-dritta">
<figcaption>Il moto è lo stesso di prima, ma ora l'asse verticale ha un significato: ogni punto della linea è un punto preciso della circonferenza.</figcaption>
</figure>

Quando la linea è verticale, tutti i punti della circonferenza si muovono nello stesso tempo. Ma ora possiamo inclinarla, e otteniamo:

<figure class="tempo" id="f-s">
<figcaption>La linea è descritta da $t = t_0 + k \cdot s$, dove $t_0$ è il nostro tempo e $k$ dice quanto è inclinata (con $k = 0$ è verticale). Tratteggiati, il nostro tempo e il cerchio di prima, quello con la linea verticale. Provate ad aumentare $k$: B e D si allontanano sempre di più dalla linea tratteggiata, uno nel futuro e l'altro nel passato. Con $k = 1$ la curva si richiude, perché i due estremi distano esattamente un giro; andando oltre, si annoda su se stessa.</figcaption>
</figure>

Cosa sta succedendo? Il punto A segue il nostro tempo. B sta sopra, quindi è più avanti: si muove già nel futuro. D sta sotto, quindi è rimasto indietro, nel passato. E C? È il punto in cui abbiamo tagliato: un estremo vive nel futuro e l'altro nel passato, e per questo la curva si apre.

## Seconda risposta: l'altezza

E se l'asse verticale fosse l'altezza $h$ rispetto all'asse orizzontale? Con questa definizione, guardiamo come si spostano i quattro punti mentre il tempo scorre normalmente:

<figure class="tempo" id="f-h-punti">
<figcaption>Le frecce tratteggiate sono le altezze $h$ dei quattro punti, misurate dall'asse orizzontale: si allungano e si accorciano mentre il cerchio gira. Qui sotto, ogni punto si muove lungo una sinusoide: A su quella in basso, C su quella in alto, B e D insieme su quella in mezzo. Tra la più bassa e la più alta c'è una fascia. Il tratto di linea verticale che cade nella fascia, da A a C, è proprio la circonferenza qui sopra, vista di profilo.</figcaption>
<div class="note">Cosa rappresenta, quindi, un punto $(t, h)$ di questo grafico? Non un punto preciso della circonferenza, come prima, ma tutti quelli che all'istante $t$ si trovano ad altezza $h$. Per trovarli basta mettere $y = h$ nell'equazione del cerchio e ricavare $x$:
$$x = \cos t \pm \sqrt{1 - (h - \sin t)^2}$$</div>
</figure>

Notiamo che, istante per istante, la linea verticale interseca questa mega sinusoide, e il tratto di intersezione, disegnato nel piano, diventa la circonferenza.

E se incliniamo la linea? Otteniamo una linea che attraversa istanti diversi, e quindi un cerchio fatto di **diversi momenti del tempo**! Basta inclinarla di poco per accorgersene:

<figure class="tempo" id="f-h-uovo">
<figcaption>La linea è descritta da $t = t_0 + k \cdot h$, con il tempo fermo a $t_0 = 0$ e $k$ che va da $0$ a $0{,}2$. Tratteggiati, la linea verticale e il cerchio di prima.</figcaption>
</figure>

**All'altezza 0 il cerchio è quello di adesso**. **Sopra lo vediamo un po' nel futuro**, quando è già salito; **sotto un po' nel passato**, quando era ancora più in basso. Per questo si allunga, e diventa una sorta di uovo. E più incliniamo la linea, più si deforma:

<figure class="tempo" id="f-kcresce">
<figcaption>Il tempo è sempre fermo a $t_0 = 0$: cambia solo $k$, che ora arriva fino a $1$.</figcaption>
</figure>

Proviamo ora ad estremizzare. Più incliniamo la linea, più il futuro e il passato che vediamo si allontanano dal presente; se esageriamo, non rischiamo di vederlo **in più posti contemporaneamente**? Proviamo:

<figure class="tempo" id="f-h-estremo">
<figcaption>Ora $k$ va da $1$ a $4{,}5$: il cerchio va in pezzi, e alla fine ogni punto compare tre volte. Il grafico qui sotto spiega perché: ogni volta che la linea incrocia la sinusoide di un punto, quel punto compare.</figcaption>
</figure>

Provate ora voi.

<figure class="tempo" id="f-obliqua">
<figcaption>In arancione la linea di adesso, in rosso quelle dei secondi appena passati; tratteggiati, la linea verticale e il cerchio di prima. Provate ad aumentare $k$: finché $k$ è minore di $1$, la linea incrocia ogni sinusoide una volta sola, e la curva si deforma ma resta intera. Con $k = 1$ siamo al limite: la linea è inclinata quanto il tratto più ripido delle sinusoidi, e a ogni giro la curva fa per un istante una punta, una volta in A e una volta in C. Andando oltre, in certi momenti la linea incrocia la stessa sinusoide tre volte, e la curva si spezza: in basso si stacca una goccia, che si rimpicciolisce e sparisce; in alto ne nasce una dal nulla, che cresce e si unisce al resto.</figcaption>
</figure>

## Terza risposta: l'altezza dal centro

E se l'asse verticale fosse ancora un'altezza, ma misurata **rispetto al centro della circonferenza**? Chiamiamola $v$: A, il punto più basso, sta in $v = -1$; C, il più alto, in $v = 1$; B e D, alla stessa altezza del centro, in $v = 0$.

<figure class="tempo" id="f-v-dritta">
<figcaption>Prima i punti salivano e scendevano lungo le sinusoidi. Ora l'altezza è misurata dal centro, che si sposta insieme a loro: ogni punto resta sempre allo stesso $v$ (le frecce tratteggiate), e nel grafico si muove in orizzontale.</figcaption>
<div class="note">Cosa rappresenta un punto $(t, v)$ di questo grafico? I due punti della circonferenza che stanno ad altezza $v$ dal centro, uno a destra e uno a sinistra, visti all'istante $t$ (in A e in C i due coincidono):
$$x = \cos t \pm \sqrt{1 - v^2}, \qquad y = v + \sin t$$</div>
</figure>

Se proviamo anche questa volta a inclinare la linea verticale, otteniamo che **l'emisfero nord della circonferenza vive sempre nel futuro**, e quindi è sempre in anticipo, mentre **l'emisfero sud vive sempre nel passato**:

<figure class="tempo" id="f-v-uovo">
<figcaption>La linea è descritta da $t = t_0 + k \cdot v$, con il tempo fermo a $t_0 = 0$ e $k = 0{,}2$. Tratteggiati, la linea verticale e il cerchio di prima. B e D, che stanno all'altezza del centro, restano nel presente.</figcaption>
</figure>

Sembra quasi lo stesso uovo della seconda risposta. Per vedere la differenza, spostiamo la circonferenza in alto e confrontiamo le due altezze, con la stessa inclinazione:

<figure class="tempo" id="f-confronto">
<figcaption>In entrambi i casi il tempo è fermo a $t_0 = \pi/2$ e $k = 0{,}2$. Tratteggiati, la linea verticale e il cerchio di prima.</figcaption>
</figure>

Con la seconda risposta conta l'altezza rispetto all'asse orizzontale, e qui la circonferenza sta tutta sopra: **tutti i suoi punti sono nel futuro** (solo A, che sta ad altezza 0, è nel presente), e quindi tutta la circonferenza è più avanti. Con la terza risposta no, perché conta solo l'altezza rispetto al centro: **il nord è più avanti, il sud è più indietro**, ovunque si trovi la circonferenza.

<figure class="tempo" id="f-v">
<figcaption>In arancione la linea di adesso, in rosso quelle dei secondi appena passati; tratteggiati, la linea verticale e il cerchio di prima. Provate ad aumentare $k$: qui la linea incontra ogni punto una volta sola, quindi la curva resta sempre chiusa e tutta intera, per qualsiasi $k$. Finché $k$ è minore di $1$ si deforma e basta. Con $k = 1$ siamo al limite: a ogni giro, quando il cerchio tratteggiato è tutto a sinistra e scende più veloce, la curva fa per un istante una punta in D. Andando oltre, chi sta più in alto è così avanti nel futuro da essere già sceso sotto chi stava più in basso: la curva si ripiega e si annoda su se stessa, a partire dal lato sinistro.</figcaption>
</figure>

## Extra: Tenet e rumore

Finora la linea si è solo inclinata, ma possiamo farle fare quello che vogliamo. Nel video ci sono altri due casi curiosi.

Il primo è **l'effetto Tenet**, come nel film. Spezziamo la linea in due: la metà di sopra va avanti nel tempo, quella di sotto va indietro. Il risultato cambia molto a seconda di cosa rappresenta l'asse verticale:

<figure class="tempo" id="f-tenet">
<figcaption>La metà di sopra della linea vive in $t = t_0 + \tau$, quella di sotto in $t = t_0 - \tau$, con $t_0 = 0$ e $\tau$ che cresce fino a un giro intero. Tratteggiati, la linea e il cerchio di partenza.</figcaption>
</figure>

Con l'altezza $h$ il taglio è l'asse orizzontale: sopra vediamo il cerchio che va avanti, sotto quello che va indietro. Dopo un quarto di giro compaiono **due cerchi interi**, e ogni punto si vede due volte; dopo tre quarti **il cerchio sparisce**, ridotto a un punto solo.

Con l'altezza $v$ il cerchio si taglia in orizzontale, da D a B: **i due emisferi si separano**, si incrociano dalla parte opposta e si ricongiungono al punto di partenza, uno nel futuro e l'altro nel passato.

Il secondo è **il rumore**: la linea trema, e ogni altezza vive in un istante un po' diverso da quella accanto. Con l'altezza dal centro $v$, la circonferenza si sfrangia:

<figure class="tempo" id="f-rumore">
<figcaption>La linea è descritta da $t = t_0 + k \cdot \text{rumore}(v)$. Con $k = 0$ torna dritta; provate ad aumentarlo. Tratteggiati, la linea verticale e il cerchio di prima.</figcaption>
</figure>

## Divertitevi voi ora!

Qui potete combinare le tre risposte con tutte le linee viste finora, e aggiungere la scia e il rumore:

<figure class="tempo" id="f-finale"></figure>

<!-- ========== CAPITOLI: ogni titolo "##" diventa un capitolo, da solo. Senza JavaScript si legge tutto di fila. ========== -->

<style>
.capitoli { display:flex; flex-wrap:wrap; gap:8px; margin:24px 0; scroll-margin-top:72px; font-family:system-ui,sans-serif; font-size:.85rem; line-height:1.4; }
.capitoli a, .capitoli-passo a { padding:5px 12px; border:1px solid #9994; border-radius:999px; text-decoration:none; }
.capitoli a:hover, .capitoli-passo a:hover { border-color:currentColor; }
.capitoli a[aria-current] { background:#ffb347; border-color:#ffb347; color:#18202a; font-weight:600; }
.capitoli-passo { display:flex; flex-wrap:wrap; justify-content:space-between; gap:10px; margin:40px 0 24px; font-family:system-ui,sans-serif; font-size:.9rem; line-height:1.4; }
.capitoli-passo a:last-child:not(:first-child), .capitoli-passo a.avanti { margin-left:auto; }
.capitolo[hidden] { display:none; }
.capitolo h2 { scroll-margin-top:72px; }
</style>

<script>
(() => {
  const article = document.currentScript.closest('article');
  if (!article) return;
  const make = (tag, props) => Object.assign(document.createElement(tag), props);
  const chapters = [];
  const open = (id, title) => { const box = make('section', { className: 'capitolo' }); chapters.push({ id, title, box }); return box; };
  let box = open('introduzione', 'Introduzione');
  for (const node of [...article.childNodes]) {
    if (/^(STYLE|SCRIPT)$/.test(node.nodeName)) continue;
    // Nell'indice basta la parte dopo i due punti: "Prima risposta: lo srotolamento" diventa "Lo srotolamento".
    if (node.nodeName === 'H2') { const t = node.textContent.split(': ').pop(); box = open(node.id, t[0].toUpperCase() + t.slice(1)); }
    box.append(node);
  }
  const link = (c, text, className = '') => make('a', { href: '#' + c.id, textContent: text, className });
  // I bottoni dei capitoli stanno sia in cima sia in fondo.
  const [index, bottom] = ['Capitoli', 'Capitoli, in fondo'].map(ariaLabel => {
    const nav = make('nav', { className: 'capitoli', ariaLabel });
    nav.append(...chapters.map((c, i) => link(c, `${i + 1}. ${c.title}`)));
    return nav;
  });
  chapters.forEach((c, i) => {
    const step = make('nav', { className: 'capitoli-passo', ariaLabel: 'Capitolo precedente e successivo' });
    if (i) step.append(link(chapters[i - 1], '← ' + chapters[i - 1].title));
    if (chapters[i + 1]) step.append(link(chapters[i + 1], chapters[i + 1].title + ' →', 'avanti'));
    c.box.append(step);
  });
  article.prepend(index, ...chapters.map(c => c.box), bottom);

  let current = chapters[0];
  const show = () => chapters.forEach((c, i) => {
    c.box.hidden = c !== current;
    for (const { children } of [index, bottom]) c === current ? children[i].setAttribute('aria-current', 'page') : children[i].removeAttribute('aria-current');
  });
  const go = () => {
    const id = decodeURIComponent(location.hash.slice(1)), found = id ? chapters.find(c => c.id === id) : chapters[0];
    if (!found) return;
    current = found; show();
    index.scrollIntoView();
  };
  location.hash ? go() : show();
  addEventListener('hashchange', go);
  // "Copia testo" prende solo ciò che è visibile: per quel clic si aprono tutti i capitoli.
  const copying = e => e.target.closest && e.target.closest('button[onclick*="clipboard"]');
  document.addEventListener('click', e => { if (copying(e)) chapters.forEach(c => { c.box.hidden = false; }); }, true);
  document.addEventListener('click', e => { if (copying(e)) show(); });
})();
</script>

<!-- ========== DA QUI IN GIÙ: CODICE DEI GRAFICI, NON SERVE TOCCARLO ========== -->

<style>
.tempo { position:relative; container-type:inline-size; margin:32px 0 40px; padding:16px; background:#18202a; color:#e8edf2; border-radius:10px; font-family:system-ui,sans-serif; line-height:1.5; }
.tempo * { box-sizing:border-box; }
.tempo figcaption, .tempo .note { margin-top:12px; color:#9aa8b6; font-size:.85rem; text-align:left; }
.tempo figcaption:not(:last-child) { margin-bottom:12px; }
.tempo canvas { display:block; width:100%; height:330px; }
.tempo .pair { display:grid; grid-template-columns:minmax(0,1fr) minmax(0,2fr); gap:20px; }
.tempo .quad { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:20px; }
.tempo .quad canvas { height:180px; }
.tempo .two canvas + canvas { height:220px; margin-top:12px; }
.tempo .two { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:20px; text-align:center; }
.tempo .title, .tempo .formula { font-size:.85rem; color:#9aa8b6; }
.tempo .formula { min-height:1.8em; }
.tempo .controls { display:grid; grid-template-columns:11em minmax(0,1fr) 6.5em; align-items:center; gap:8px 12px; margin-top:12px; font-size:.9rem; }
.tempo .controls input { width:100%; min-width:0; margin:0; }
.tempo .controls + .pair { margin-top:16px; }
.tempo .controls output { font-variant-numeric:tabular-nums; }
.tempo .toggle { display:block; width:64px; margin:0 0 8px auto; padding:4px 0; color:#ffb347; border:1px solid currentColor; border-radius:6px; background:#18202a; font:inherit; font-size:.85rem; cursor:pointer; }
.tempo .toggle:has(+ canvas) { position:absolute; top:16px; right:16px; margin:0; }
.tempo .t { color:#ffb347; accent-color:#ffb347; }
.tempo .c { color:#ff7070; accent-color:#ff7070; }
.tempo .choices { display:flex; flex-wrap:wrap; gap:6px 20px; margin:0 0 10px; padding:0; border:0; font-size:.9rem; }
.tempo .choices legend { float:left; margin-right:20px; color:#9aa8b6; }
.tempo .choices label { display:flex; align-items:center; gap:6px; cursor:pointer; }
.tempo .choices input { accent-color:#ffb347; }
.tempo [hidden] { display:none !important; }
.tempo :focus-visible { outline:2px solid #e8edf2; outline-offset:2px; }
.tempo .three { grid-template-columns:repeat(3,minmax(0,1fr)); gap:12px; }
.tempo .three canvas { height:200px; }
@container (max-width:480px) {
  .tempo .three { grid-template-columns:minmax(0,1fr); }
}
@container (max-width:700px) {
  .tempo .pair { grid-template-columns:minmax(0,1fr); }
  .tempo canvas { height:280px; }
  .tempo .quad canvas { height:130px; }
  .tempo .controls { grid-template-columns:minmax(0,1fr) auto; grid-auto-flow:dense; }
  .tempo .toggle:has(+ .pair) { position:absolute; top:16px; right:16px; margin:0; }
  .tempo .controls label { grid-column:1; }
  .tempo .controls output { grid-column:2; }
  .tempo .controls input { grid-column:1 / -1; }
}
</style>

<script>
(() => {
const PI = Math.PI, T_MAX = 4 * PI, R = 2.3;
const $ = id => document.getElementById(id);
const COL = { t: '#ffb347', c: '#ff7070', muted: '#9aa8b6', bg: '#10151c' };
const GRID = 'rgba(255,255,255,.08)', AXIS = 'rgba(255,255,255,.35)';
const mod = (a, b) => ((a % b) + b) % b;

/* ---------- Tagli: t = time(u, t0, k), con u = altezza h, srotolamento s o altezza dal centro v ---------- */
const noiseH = v => (Math.sin(5 * v + 1) + 0.6 * Math.sin(11 * v + 2.3) + 0.4 * Math.sin(23 * v + 0.7)) / 2;
const noiseS = s => (Math.sin(3 * s + 1) + 0.6 * Math.sin(7 * s + 2.3) + 0.4 * Math.sin(15 * s + 0.7)) / 2;
const CUTS = {
  h: {
    dritta:  { formula: 't = t₀', time: (h, t0) => t0 },
    obliqua: { formula: 't = t₀ + k·h', amt: 1, min: 0, max: 8, time: (h, t0, k) => t0 + k * h },
    sinusoide: { formula: 't = t₀ + k·sin(πh)', amt: 0.8, min: 0, max: 3, time: (h, t0, k) => t0 + k * Math.sin(PI * h) },
    rumore:  { formula: 't = t₀ + k·rumore(h)', amt: 0.6, min: 0, max: 2, time: (h, t0, k) => t0 + k * noiseH(h) },
    meta:    { formula: 'sopra lo 0: t = t₀ + k (futuro) · sotto lo 0: t = t₀ − k (passato)', amt: 1, min: 0, max: 2 * PI,
               split: true, time: (h, t0, k) => h >= 0 ? t0 + k : t0 - k },
  },
  s: {
    dritta:  { formula: 't = t₀', time: (s, t0) => t0 },
    obliqua: { formula: 't = t₀ + k·s', amt: 1, min: -3, max: 3, time: (s, t0, k) => t0 + k * s },
    sinusoide: { formula: 't = t₀ + k·sin s', amt: 0.8, min: 0, max: 3, time: (s, t0, k) => t0 + k * Math.sin(s) },
    rumore:  { formula: 't = t₀ + k·rumore(s)', amt: 0.6, min: 0, max: 2, time: (s, t0, k) => t0 + k * noiseS(s) },
    meta:    { formula: 'metà destra: t = t₀ + k (futuro) · metà sinistra: t = t₀ − k (passato)', amt: 1, min: 0, max: 2 * PI,
               split: true, time: (s, t0, k) => s >= 0 ? t0 + k : t0 - k },
  },
  v: {
    dritta:  { formula: 't = t₀', time: (v, t0) => t0 },
    obliqua: { formula: 't = t₀ + k·v', amt: 1, min: 0, max: 5, time: (v, t0, k) => t0 + k * v },
    sinusoide: { formula: 't = t₀ + k·sin(πv)', amt: 0.8, min: 0, max: 3, time: (v, t0, k) => t0 + k * Math.sin(PI * v) },
    rumore:  { formula: 't = t₀ + k·rumore(v)', amt: 0.6, min: 0, max: 2, time: (v, t0, k) => t0 + k * noiseH(v) },
    meta:    { formula: 'metà nord: t = t₀ + k (futuro) · metà sud: t = t₀ − k (passato)', amt: 1, min: 0, max: 2 * PI,
               split: true, time: (v, t0, k) => v >= 0 ? t0 + k : t0 - k },
  },
};
// Ogni linea ha una gemella col rumore: 'obliqua+' è 'obliqua' che trema, di quanto dice jitter.
const jitter = { amount: 0 };
for (const [axis, cuts] of Object.entries(CUTS)) for (const [name, cut] of Object.entries(cuts)) {
  const noise = axis === 's' ? noiseS : noiseH;
  cuts[name + '+'] = { ...cut, time: (u, t0, k) => cut.time(u, t0, k) + jitter.amount * noise(u) };
}
// I quattro punti notevoli della circonferenza: basso, destra, alto, sinistra.
const LANDMARKS = [['A', 0], ['B', PI / 2], ['C', PI], ['D', -PI / 2]];
// Con gli assi s e v ogni punto della circonferenza ha un posto fisso sull'asse verticale.
const place = (axis, s) => axis === 'v' ? -Math.cos(s) : s;
const point = (s, t) => [Math.cos(t) + Math.sin(s), Math.sin(t) - Math.cos(s)];
// Con t = t₀ + k·s la curva si richiude solo se k è intero.
const isLeaning = (axis, line) => axis === 's' && line.startsWith('obliqua');
const isOpen = (axis, line, k) => isLeaning(axis, line) && Math.abs(k - Math.round(k)) > 1e-6;

function pieces(axis, cut) {
  const [a, m, b] = { h: [-2, 0, 2], s: [-PI, 0, PI], v: [-1, 0, 1] }[axis];
  return cut.split ? [[a, m - 1e-9], [m, b]] : [[a, b]];
}

// Dove finiscono A, B, C, D: elenco di { name, u, t, x, y }.
function landmarks(axis, line, t0, k) {
  const time = u => CUTS[axis][line].time(u, t0, k), out = [];
  const add = (name, s, u, t) => { const [x, y] = point(s, t); out.push({ name, u, t, x, y }); };
  if (axis !== 'h') {
    for (const [name, s] of LANDMARKS) { const u = +place(axis, s).toFixed(9); add(name, s, u, time(u)); }
    return out;
  }
  // Con l'asse h il punto s compare a ogni altezza h che risolve h = sin(t(h)) − cos s:
  // può succedere più di una volta, o mai.
  for (const [name, s] of LANDMARKS) {
    const f = h => h - Math.sin(time(h)) + Math.cos(s), N = 1601;
    for (let i = 0; i < N; i++) {
      let a = -2.001 + 4.002 * i / N, b = -2.001 + 4.002 * (i + 1) / N;
      if (f(a) * f(b) > 0) continue;
      for (let j = 0; j < 30; j++) { const m = (a + b) / 2; f(a) * f(m) <= 0 ? b = m : a = m; }
      if (Math.abs(f(b)) < 1e-4) add(name, s, b, time(b));   // scarta i salti, che non sono soluzioni
    }
  }
  return out;
}

/* ---------- Linee che non sono del tipo t = time(u): quella orizzontale e quella che ruota ----------
   seg = { t, dt, u, du, hi, noise }: il tratto visibile, t + dt·p e u + du·p con p da −1 a 1.
   Il rumore sposta la linea di traverso: nel tempo se è verticale, in altezza se è orizzontale. */
function segPoint(seg, p) {
  const b = seg.du / seg.hi, a = seg.dt / (2 * PI), n = seg.noise ? seg.noise * noiseH(p * (seg.hi * Math.abs(b) + 2 * PI * Math.abs(a))) : 0;
  return [seg.u + seg.du * p - 0.25 * seg.hi * a * n, seg.t + seg.dt * p + b * n];
}
function segPath(axis, seg) {
  return (p, X, Y) => {
    const N = 4000, at = q => segPoint(seg, q);
    if (axis === 'h') {   // come in trace: a ogni altezza i due punti del cerchio di quell'istante
      let left = [], right = [];
      const flush = () => {
        // I due lati si uniscono solo dove il cerchio finisce davvero, non dove finisce il grafico.
        const n = left.length - 1, near = i => right[i][0] - left[i][0] < 0.25;
        if (n > 0) {
          const path = [...right, ...(near(n) ? left.reverse() : [])];
          path.forEach(([x, y], i) => i ? p.lineTo(X(x), Y(y)) : p.moveTo(X(x), Y(y)));
          if (path.length === right.length) left.forEach(([x, y], i) => i ? p.lineTo(X(x), Y(y)) : p.moveTo(X(x), Y(y)));
          const [rx, ry] = right[0], [lx, ly] = path.length === right.length ? left[0] : left[n];
          if (rx - lx < 0.25) { p.moveTo(X(lx), Y(ly)); p.lineTo(X(rx), Y(ry)); }
        }
        left = []; right = [];
      };
      for (let i = 0; i <= N; i++) {
        const [h, t] = at(2 * i / N - 1), q = 1 - (h - Math.sin(t)) ** 2;
        if (q < 0) { flush(); continue; }
        left.push([Math.cos(t) - Math.sqrt(q), h]); right.push([Math.cos(t) + Math.sqrt(q), h]);
      }
      return flush();
    }
    const end = axis === 'v' && Math.abs(seg.du) > 1 ? 1 / Math.abs(seg.du) : 1;   // v va solo da −1 a 1
    for (const side of axis === 'v' ? [1, -1] : [1]) for (let i = 0; i <= N; i++) {
      const [u, t] = at(end * (2 * i / N - 1)), s = axis === 'v' ? side * Math.acos(Math.max(-1, Math.min(1, -u))) : u, [x, y] = point(s, t);
      i ? p.lineTo(X(x), Y(y)) : p.moveTo(X(x), Y(y));
    }
  };
}
// Dove il tratto incontra A, B, C, D. Con s e v una linea orizzontale segue sempre gli stessi punti: niente pallini.
function segMarks(axis, seg) {
  const out = [], N = 1601, END = 1 + 1e-6;
  if (axis !== 'h' && Math.abs(seg.du) < 1e-6) return out;
  for (const [name, s] of LANDMARKS) {
    const spot = +place(axis, s).toFixed(9);
    const f = q => { const [u, t] = segPoint(seg, q); return u - (axis === 'h' ? Math.sin(t) - Math.cos(s) : spot); };
    for (let i = 0; i < N; i++) {
      let a = END * (2 * i / N - 1), b = END * (2 * (i + 1) / N - 1);
      if (f(a) * f(b) > 0) continue;
      for (let j = 0; j < 30; j++) { const m = (a + b) / 2; f(a) * f(m) <= 0 ? b = m : a = m; }
      const [u, t] = segPoint(seg, b), [x, y] = point(s, t);
      out.push({ name, u, t, x, y });
    }
  }
  return out;
}

/* ---------- Disegno ---------- */
function setup(canvas) {
  const w = canvas.clientWidth, h = canvas.clientHeight, d = devicePixelRatio || 1;
  if (canvas.width !== Math.round(w * d) || canvas.height !== Math.round(h * d)) {
    canvas.width = Math.round(w * d); canvas.height = Math.round(h * d);
  }
  const g = canvas.getContext('2d');
  g.setTransform(d, 0, 0, d, 0, 0); g.clearRect(0, 0, w, h);
  g.font = '13px system-ui, sans-serif'; g.lineJoin = 'round';
  return { g, w, h };
}
function line(g, x1, y1, x2, y2, color, width = 1, dash = []) {
  g.beginPath(); g.moveTo(x1, y1); g.lineTo(x2, y2);
  g.setLineDash(dash); g.strokeStyle = color; g.lineWidth = width; g.stroke(); g.setLineDash([]);
}
function label(g, text, x, y, align = 'center') {
  g.fillStyle = COL.muted; g.textAlign = align; g.textBaseline = 'middle'; g.fillText(text, x, y);
}
function badge(g, text, x, y) {
  const half = text.length > 1 ? 7 : 0;
  g.beginPath(); g.arc(x - half, y, 9, PI / 2, 3 * PI / 2); g.arc(x + half, y, 9, -PI / 2, PI / 2); g.closePath();
  g.fillStyle = '#fff'; g.fill();
  g.fillStyle = COL.bg; g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText(text, x, y + 1);
}

// Più pallini insieme: B e D hanno la stessa altezza, e se cadono nello stesso punto ne condividono uno.
function badges(g, list) {
  const groups = [];
  for (const m of list) {
    const same = groups.find(q => Math.hypot(q.px - m.px, q.py - m.py) < 1);
    if (!same) groups.push({ ...m }); else if (!same.name.includes(m.name)) same.name += ' ' + m.name;
  }
  for (const q of groups) badge(g, q.name, q.px, q.py);
}

// Aggiunge a p il contorno del fotogramma all'istante t0.
function trace(p, X, Y, axis, name, t0, k, fine) {
  const cut = CUTS[axis][name];
  if (axis !== 'h') {
    const N = fine ? 1500 : 300;
    // Con v le due metà sono sud e nord: si taglia in B e in D.
    const parts = axis === 'v' && cut.split ? [[-PI / 2 + 1e-9, PI / 2 - 1e-9], [PI / 2 + 1e-9, 3 * PI / 2 - 1e-9]] : pieces('s', cut);
    for (const [a, b] of parts) {
      for (let i = 0; i <= N; i++) {
        const s = a + (b - a) * i / N, [x, y] = point(s, cut.time(place(axis, s), t0, k));
        i ? p.lineTo(X(x), Y(y)) : p.moveTo(X(x), Y(y));
      }
      if (!isOpen(axis, name, k)) p.closePath();
    }
    return;
  }
  // Per ogni altezza h: x = cos t ± sqrt(1 − (h − sin t)²). Altezze consecutive formano un pezzo chiuso.
  const N = fine ? 9200 : 1840;
  let left = [], right = [];
  const flush = () => {
    if (left.length > 1) {
      [...right, ...left.reverse()].forEach(([x, y], i) => i ? p.lineTo(X(x), Y(y)) : p.moveTo(X(x), Y(y)));
      p.closePath();
    }
    left = []; right = [];
  };
  for (let i = 0; i < N; i++) {
    const h = -R + 2 * R * (i + 0.5) / N;
    if (cut.split && i === N / 2) flush();
    const t = cut.time(h, t0, k), q = 1 - (h - Math.sin(t)) ** 2;
    if (q < 0) { flush(); continue; }
    const c = Math.cos(t), r = Math.sqrt(q);
    left.push([c - r, h]); right.push([c + r, h]);
  }
  flush();
}

const layer = document.createElement('canvas');
// o: { axis, line, t0, k, win, ghost, marks }
function drawFrame(canvas, o) {
  const { g, w, h } = setup(canvas);
  const u = Math.min(w, h) / (2 * R), X = x => w / 2 + x * u, Y = y => h / 2 - y * u;
  for (let i = -2; i <= 2; i++) {
    line(g, X(i), Y(-R), X(i), Y(R), i ? GRID : AXIS);
    line(g, X(-R), Y(i), X(R), Y(i), i ? GRID : AXIS);
    if (i) { label(g, i, X(i), Y(0) + 12); label(g, i, X(0) - 12, Y(i)); }
  }
  label(g, 'x', X(R) - 6, Y(0) - 12); label(g, 'y', X(0) + 12, Y(R) + 8);
  g.beginPath(); g.arc(X(0), Y(0), u, 0, 2 * PI);
  g.setLineDash([2, 5]); g.strokeStyle = COL.muted; g.lineWidth = 1; g.stroke(); g.setLineDash([]);
  if (o.win) {
    const curve = isLeaning(o.axis, o.line), n = Math.ceil(o.win / (curve ? 0.06 : 0.15));
    // Dal fotogramma più vecchio (trasparente) al più recente: ognuno cancella ciò che copre e lo ridipinge
    // con la propria intensità, così ogni punto sbiadisce in base all'ultima volta che è stato toccato.
    layer.width = canvas.width; layer.height = canvas.height;
    const l = layer.getContext('2d');
    l.setTransform(g.getTransform()); l.fillStyle = COL.c;
    l.strokeStyle = COL.c; l.lineWidth = 1;
    for (let i = n - 1; i >= 1; i--) {
      const fresh = 1 - i / n;
      const p = new Path2D();
      trace(p, X, Y, o.axis, o.line, o.t0 - o.win * i / n, o.k, false);
      if (curve) { l.globalAlpha = 0.45 * fresh; l.stroke(p); continue; }
      l.globalCompositeOperation = 'destination-out'; l.globalAlpha = 1; l.fill(p);
      l.globalCompositeOperation = 'source-over'; l.globalAlpha = 0.4 * fresh; l.fill(p);
      l.globalAlpha = 0.5 * fresh; l.stroke(p);
    }
    g.save(); g.setTransform(1, 0, 0, 1, 0, 0); g.drawImage(layer, 0, 0); g.restore();
  }
  if (o.ghost) {
    g.beginPath(); g.arc(X(Math.cos(o.t0)), Y(Math.sin(o.t0)), u, 0, 2 * PI);
    g.setLineDash([7, 5]); g.strokeStyle = COL.t; g.lineWidth = 1.5; g.stroke(); g.setLineDash([]);
  }
  const color = o.win || o.orange ? COL.t : COL.c, p = new Path2D();
  if (o.path) o.path(p, X, Y); else trace(p, X, Y, o.axis, o.line, o.t0, o.k, true);
  if (!o.path && !isLeaning(o.axis, o.line)) { g.globalAlpha = 0.16; g.fillStyle = color; g.fill(p); g.globalAlpha = 1; }
  g.strokeStyle = color; g.lineWidth = 2.5; g.stroke(p);
  if (o.heights && o.axis === 'h') {   // altezza di A, B, C, D dall'asse orizzontale: una freccia dall'asse a ogni punto
    for (const [, s] of LANDMARKS) {
      const [px, py] = point(s, o.t0), x = X(px), dir = Math.sign(py), len = Math.abs(py) * u - 10;   // si ferma al bordo del pallino
      if (len < 2) continue;
      const tip = Y(0) - dir * len, back = tip + dir * 7, color = '#e8edf2';
      line(g, x, Y(0), x, tip, color, 1.5, [4, 3]);
      if (len > 12) { line(g, x - 4, back, x, tip, color, 1.5); line(g, x + 4, back, x, tip, color, 1.5); }
    }
  } else if (o.heights) {   // quote a sinistra del cerchio, come nei disegni tecnici: altezza di A, B, C, D dal centro
    const cx = Math.cos(o.t0), cy = Math.sin(o.t0), q = X(cx - 1.4), color = '#e8edf2';
    line(g, q - 6, Y(cy), X(cx + 1), Y(cy), COL.muted, 1, [2, 4]);
    for (const v of [1, -1]) {
      const y = Y(cy + v), back = y + v * 7;
      line(g, q - 6, y, X(cx), y, COL.muted, 1, [2, 4]);
      line(g, q, Y(cy), q, y, color, 1.5, [4, 3]);
      line(g, q - 4, back, q, y, color, 1.5); line(g, q + 4, back, q, y, color, 1.5);
    }
    g.beginPath(); g.arc(X(cx), Y(cy), 2.5, 0, 2 * PI); g.fillStyle = color; g.fill();
    for (const [n, v] of [['1', 1], ['0', 0], ['−1', -1]]) label(g, (w > 7 * u ? 'v = ' : '') + n, q - 10, Y(cy + v), 'right');
  }
  if (o.marks !== false) for (const m of landmarks(o.axis, o.line, o.t0, o.k)) badge(g, m.name, X(m.x), Y(m.y));
  return { g, X, Y };
}

// o.unknown: l'asse verticale non è ancora stato spiegato. o.level: linea orizzontale a quell'altezza. o.spin: linea ruotata di quell'angolo attorno al centro.
function drawCut(canvas, o) {
  const { g, w, h } = setup(canvas), s = o.axis === 's', L = s ? 46 : 28, W = w - L - 14, top = 12, B = h - 26, from = o.from || 0, span = o.span || T_MAX;
  const hi = { h: 2.2, s: PI, v: 1.25 }[o.axis], lo = -hi;
  const T = t => L + (t - from) / span * W, V = v => B - (v - lo) / (hi - lo) * (B - top);
  const ticks = s ? [['−π', -PI], ['−π/2', -PI / 2], ['0', 0], ['π/2', PI / 2], ['π', PI]]
                  : (o.axis === 'v' ? [-1, 0, 1] : [-2, -1, 0, 1, 2]).map(v => [v, v]);
  if (!o.unknown) for (const [name, v] of ticks) {
    line(g, L, V(v), L + W, V(v), v ? GRID : AXIS); label(g, name, L - 8, V(v), 'right');
  }
  for (let i = 0; i <= span / PI + 1e-9; i++) {
    const n = i + Math.round(from / PI), name = { '-1': '−π', 0: '0', 1: 'π' }[n] || String(n).replace('-', '−') + 'π';
    line(g, T(n * PI), top, T(n * PI), B, n ? GRID : AXIS); label(g, name, T(n * PI), h - 10);
  }
  if (o.unknown) { line(g, L, B, L + W, B, AXIS); label(g, '?', L - 12, (top + B) / 2); }
  else label(g, o.axis, L + 10, top + 8);
  label(g, 't', L + W - 6, B - 10);
  const N = 400;
  g.save(); g.beginPath(); g.rect(L, top - 2, W + 1, B - top + 4); g.clip();
  // o.band: la fascia di altezze toccate dal cerchio, sin t − 1 <= h <= sin t + 1, e le sinusoidi di A, B e D, C.
  const wave = (d, back) => { for (let i = 0; i <= N; i++) { const t = from + span * (back ? N - i : i) / N; g.lineTo(T(t), V(Math.sin(t) + d)); } };
  if (o.band) {
    g.beginPath(); wave(1); wave(-1, true); g.fillStyle = 'rgba(255,255,255,.09)'; g.fill();
    for (const d of [-1, 0, 1]) { g.beginPath(); wave(d); g.strokeStyle = COL.muted; g.lineWidth = 1.5; g.stroke(); }
  }
  g.restore();
  if (o.seg) {   // linea qualsiasi, punto per punto; sulla fascia è più spessa dove si vede nel piano x, y
    const M = 1200;
    g.save(); g.beginPath(); g.rect(L, top, W, B - top); g.clip();
    if (o.ghost) line(g, T(o.seg.t), top, T(o.seg.t), B, COL.t, 1.5, [7, 5]);
    g.beginPath(); for (let i = 0; i <= M; i++) { const [u, t] = segPoint(o.seg, 2 * i / M - 1); g.lineTo(T(t), V(u)); }
    g.strokeStyle = COL.t; g.lineWidth = 2.5; g.globalAlpha = o.band ? 0.35 : 1; g.stroke(); g.globalAlpha = 1;
    if (o.band) {
      g.beginPath();
      for (let i = 0, inside = false; i <= M; i++) {
        const was = inside, [u, t] = segPoint(o.seg, 2 * i / M - 1); inside = Math.abs(u - Math.sin(t)) <= 1;
        if (inside) was ? g.lineTo(T(t), V(u)) : g.moveTo(T(t), V(u));
      }
      g.lineWidth = 5; g.stroke();
    }
    g.restore();
    return { g, T, V };
  }
  if (o.level !== undefined && !o.band) { line(g, L, V(o.level), L + W, V(o.level), o.orange ? COL.t : COL.c, 2.5); return { g, T, V }; }
  if (o.spin !== undefined) {
    const cx = T(from + span / 2), cy = V(0), r = W, dx = r * Math.sin(o.spin), dy = r * Math.cos(o.spin);
    g.save(); g.beginPath(); g.rect(L, top, W, B - top); g.clip();   // da un bordo all'altro
    if (o.ghost) line(g, cx, top, cx, B, COL.t, 1.5, [7, 5]);
    line(g, cx - dx, cy + dy, cx + dx, cy - dy, o.orange ? COL.t : COL.c, 2.5);
    g.restore();
    // Dove la linea esce dal grafico, come frazione di mezza larghezza (a) e mezza altezza (b).
    const a = dx / W, b = dy / (B - top), m = Math.max(Math.abs(a), Math.abs(b));
    return { g, T, V, a: a / m, b: b / m };
  }

  const cut = CUTS[o.axis][o.line];
  g.save(); g.beginPath(); g.rect(L, top - 2, W + 1, B - top + 4); g.clip();
  if (o.level !== undefined) {   // linea orizzontale sulla fascia: più spessa dove il cerchio tocca quell'altezza
    const y = V(o.level);
    g.globalAlpha = o.swept; g.fillStyle = COL.c; g.fillRect(L, top, W, y - top);
    g.globalAlpha = 0.35; line(g, L, y, L + W, y, COL.t, 2.5); g.globalAlpha = 1;
    g.beginPath();
    for (let i = 0, inside = false; i <= N; i++) {
      const was = inside, t = from + span * i / N; inside = Math.abs(o.level - Math.sin(t)) <= 1;
      if (inside) was ? g.lineTo(T(t), y) : g.moveTo(T(t), y);
    }
    g.strokeStyle = COL.t; g.lineWidth = 5; g.stroke(); g.restore();
    return { g, T, V };
  }
  // Il moto è periodico: ciò che esce da un lato rientra dall'altro.
  for (let turn = -3; turn <= 3; turn++) for (const [a, b] of pieces(o.axis, cut)) {
    const v = i => a + (b - a) * i / N, x = (i, t0) => T(cut.time(v(i), t0, o.k) + turn * span);
    if (o.win) {
      // Riga per riga: una sfumatura che finisce sulla linea e svanisce w secondi prima.
      const tail = o.win / span * W, px = 1 / g.getTransform().d, fade = g.createLinearGradient(-tail, 0, 0, 0);
      fade.addColorStop(0, 'rgba(255,112,112,0)'); fade.addColorStop(1, 'rgba(255,112,112,.5)');
      g.fillStyle = fade;
      for (let r = Math.ceil(V(b) / px); r * px < V(a); r++) {
        const y = r * px, end = T(cut.time(lo + (B - y) / (B - top) * (hi - lo), o.t0, o.k) + turn * span);
        if (end < L || end - tail > L + W) continue;
        g.translate(end, 0); g.fillRect(-tail, y, tail, px); g.translate(-end, 0);
      }
    }
    g.beginPath();
    for (let i = 0; i <= N; i++) g.lineTo(x(i, o.t0), V(v(i)));
    g.globalAlpha = o.band ? 0.35 : 1;
    g.strokeStyle = o.win || o.orange ? COL.t : COL.c; g.lineWidth = 2.5; g.stroke(); g.globalAlpha = 1;
    if (o.band) {   // più spesso il tratto dentro la fascia: è quello che si vede nel piano x, y
      g.beginPath();
      for (let i = 0, inside = false; i <= N; i++) {
        const was = inside; inside = Math.abs(v(i) - Math.sin(cut.time(v(i), o.t0, o.k))) <= 1;
        if (inside) was ? g.lineTo(x(i, o.t0), V(v(i))) : g.moveTo(x(i, o.t0), V(v(i)));
      }
      g.lineWidth = 5; g.stroke();
    }
  }
  g.restore();
  if (o.line !== 'dritta' && !o.unknown) line(g, T(o.t0), top, T(o.t0), B, COL.t, 1.5, [7, 5]);
  if (o.showK) label(g, 'k = ' + o.k.toFixed(2).replace('.', ','), L + W - 6, top + 8, 'right');
  if (o.unknown || o.marks === false) return;
  badges(g, landmarks(o.axis, o.line, o.t0, o.k).map(m => ({ name: m.name, px: T(from + mod(m.t - from, span)), py: V(m.u) })));
}

/* ---------- Figure: stato, comandi, animazione ---------- */
const figures = [], calm = matchMedia('(prefers-reduced-motion: reduce)').matches;
const el = (tag, props = {}, ...kids) => { const e = Object.assign(document.createElement(tag), props); e.append(...kids); return e; };
const canvas = text => { const c = el('canvas'); c.setAttribute('role', 'img'); c.setAttribute('aria-label', text); return c; };
const SLIDERS = {
  t0:  { text: 'Istante t₀', sym: 't₀', min: 0, max: T_MAX, step: 0.01, cls: 't' },
  k:   { text: 'Inclinazione k', sym: 'k', min: 0, max: 5, step: 0.05, cls: 'c' },
  level: { text: 'Posizione della linea', sym: 's', min: -PI, max: PI, step: 0.01, cls: 't' },
  noise: { text: 'Quanto rumore', sym: 'r', min: 0, max: 2, step: 0.05, cls: 'c' },
  angle: { text: 'Angolo', sym: 'α', min: 0, max: 180, step: 1, cls: 't', digits: 0, unit: '°' },
  win: { text: 'Quante linee (secondi)', sym: 'w', min: 0, max: 2 * PI, step: 0.01, cls: 'c' },
};

function figure(id, { state, body, sliders = {}, slidersFirst, draw, step }) {
  const root = $(id), f = { root, state, visible: true, inputs: {} };
  if (!root) return f;   // grafico tolto dal testo
  const box = el('div', { className: 'controls' });
  for (const [key, over] of Object.entries(sliders)) {
    const d = { ...SLIDERS[key], ...over }, uid = id + '-' + key;
    const lab = el('label', { htmlFor: uid, className: d.cls, textContent: d.text });
    const input = el('input', { id: uid, type: 'range', className: d.cls, min: d.min, max: d.max, step: d.step });
    const out = el('output', { className: d.cls });
    out.htmlFor = uid;
    input.oninput = () => { if (['t0', 'level', 'angle'].includes(key)) setPlaying(f, false); state[key] = +input.value; f.render(); };
    f.inputs[key] = { d, lab, input, out }; box.append(lab, input, out);
  }
  const at = slidersFirst ? body.length - 1 : body.length;   // slidersFirst: slider subito sopra i grafici
  root.prepend(...body.slice(0, at), ...(box.children.length ? [box] : []), ...body.slice(at));   // la didascalia resta sotto
  f.step = step || (dt => { state.t0 = (state.t0 + dt) % ((sliders.t0 && sliders.t0.max) || T_MAX); });   // un giro ogni 2π secondi, come nel testo
  f.render = () => {
    for (const [key, { d, input, out }] of Object.entries(f.inputs)) {
      input.value = state[key];
      out.textContent = d.sym + ' = ' + state[key].toFixed(d.digits ?? 2) + (d.unit || '');
    }
    if (root.clientWidth) draw(state, f);   // in un capitolo chiuso non si disegna
  };
  figures.push(f);
  return f;
}
const pair = () => {
  const a = canvas('La circonferenza nel piano x, y'), b = canvas('La linea del tempo');
  return { a, b, body: [el('div', { className: 'pair' }, a, b)] };
};
function frameAndCut(id, state, opts) {
  const { a, b, body } = pair();
  const o = opts.view || {};
  const f = figure(id, { ...opts, state, body: opts.between ? [a] : body, draw: s => { drawFrame(a, { ...s, ...o }); drawCut(b, { ...s, ...o }); } });
  if (opts.between && f.root) {   // cerchio, didascalia, tempo, eventuale nota
    const caption = f.root.querySelector('figcaption');
    caption ? caption.after(b) : f.root.append(b);
  }
  return f;
}

// Ogni grafico in movimento ha il suo Stop, che ferma solo lui.
const setPlaying = (f, on) => { f.playing = on; if (f.toggle) f.toggle.textContent = on ? 'Stop' : 'Play'; };
const autoplay = [], TURN = { max: 2 * PI };
const ease = x => (1 - Math.cos(PI * Math.min(1, Math.max(0, x)))) / 2;   // da 0 a 1, rallentando agli estremi
// La linea si inclina da k0 a k1 in `move` secondi e poi torna indietro, con una pausa ai due estremi.
function tilt(id, axis, k0, k1, move, view) {
  const REST = 1.2;
  autoplay.push(frameAndCut(id, { axis, line: 'obliqua', t0: 0, k: calm ? k1 : k0, time: 0 }, {
    between: true, view: { orange: true, ghost: true, showK: true, ...view },
    step: (dt, s) => {
      s.time = (s.time + dt) % (2 * (REST + move));
      s.k = k0 + (k1 - k0) * (ease((s.time - REST) / move) - ease((s.time - 2 * REST - move) / move));
    } }));
}
autoplay.push(frameAndCut('f-moto', { axis: 'h', line: 'dritta', t0: 0.8, k: 0 }, {
  between: true, view: { unknown: true, orange: true } }));
autoplay.push(frameAndCut('f-scia', { axis: 'h', line: 'dritta', t0: 2.5, k: 0, win: 2 }, {
  between: true, view: { unknown: true, marks: false } }));

{
  const names = ['Linea obliqua', 'Linea orizzontale che scende', 'Linea che ruota attorno a un punto', 'Rumore'];
  const cs = names.map(n => canvas(n + ' sul grafico temporale'));
  autoplay.push(figure('f-indagine', {
    state: { t0: 3 },
    body: [el('div', { className: 'quad' }, ...cs.map((c, i) => el('div', {}, el('div', { className: 'title', textContent: names[i] }), c)))],
    draw: ({ t0 }) => {
      const base = { axis: 'h', t0, unknown: true };
      drawCut(cs[0], { ...base, line: 'obliqua', k: 0.8 });
      drawCut(cs[1], { ...base, level: 2.2 - 4.4 * t0 / T_MAX });
      drawCut(cs[2], { ...base, spin: t0 / 2 });   // un giro completo ogni 4π secondi
      drawCut(cs[3], { ...base, line: 'rumore', k: 0.6 });
    } }));
}

autoplay.push(frameAndCut('f-h-punti', { axis: 'h', line: 'dritta', t0: 0, k: 0 }, {
  between: true, view: { orange: true, band: true, heights: true } }));

// Il tempo è fermo e cambia solo l'inclinazione: ogni grafico riparte da dove è arrivato quello prima.
tilt('f-h-uovo', 'h', 0, 0.2, 2.6, { band: true, from: -PI, span: 2 * PI });
tilt('f-kcresce', 'h', 0.2, 1, 3.5, { band: true, from: -PI, span: 2 * PI });
tilt('f-h-estremo', 'h', 1, 4.5, 7, { band: true, from: -3 * PI, span: 6 * PI });
autoplay.push(frameAndCut('f-obliqua', { axis: 'h', line: 'obliqua', t0: 0, k: 0.2, win: 1.5 }, {
  sliders: { k: {} }, view: { ghost: true, band: true, from: -PI },
  step: (dt, s) => { s.t0 = (s.t0 + dt) % (2 * PI); } }));

{
  const c = canvas('La circonferenza che si srotola in un segmento lungo 2π');
  // Gira da solo: pausa sul cerchio, si srotola, pausa sulla linea, si riarrotola.
  const REST = 1.2, MOVE = 2.6, LOOP = 2 * (REST + MOVE);
  autoplay.push(figure('f-srotola', {
    state: { time: 0, u: calm ? 1 : 0 }, body: [c],   // senza animazioni si vede già srotolato
    step: (dt, s) => {
      s.time = (s.time + dt) % LOOP;
      s.u = ease((s.time - REST) / MOVE) - ease((s.time - 2 * REST - MOVE) / MOVE);
    },
    draw: ({ u }) => {
      const { g, w, h } = setup(c);
      // A resta fermo; il resto si raddrizza fino a diventare l'asse verticale s.
      const k = Math.min((h - 30) / (2 * PI), (w - 60) / 5), x0 = w / 2 + 0.9 * k, y0 = h / 2;
      const bend = 1 - u, turn = u * PI / 2;   // curvatura (la lunghezza resta 2π) e direzione in A
      const pos = s => {
        const [dx, dy] = bend < 1e-4 ? [0, s]
          : [(Math.sin(turn + bend * s) - Math.sin(turn)) / bend, (Math.cos(turn) - Math.cos(turn + bend * s)) / bend];
        return [x0 + dx * k, y0 - dy * k];
      };
      line(g, x0, y0 - PI * k, x0, y0 + PI * k, AXIS);
      ['−π', '−π/2', '0', 'π/2', 'π'].forEach((n, i) => {
        const y = y0 - (i - 2) * PI / 2 * k;
        line(g, x0 - 4, y, x0 + 4, y, AXIS); label(g, n, x0 + 18, y, 'left');
      });
      label(g, 's', x0 + 18, y0 - 0.75 * PI * k, 'left');
      g.beginPath(); for (let i = -200; i <= 200; i++) g.lineTo(...pos(PI * i / 200));
      g.strokeStyle = COL.t; g.lineWidth = 2.5; g.stroke();
      for (const [name, s] of LANDMARKS) badge(g, name, ...pos(s));
    } }));
}

autoplay.push(frameAndCut('f-s-dritta', { axis: 's', line: 'dritta', t0: 0.8, k: 0 }, {
  between: true, view: { orange: true } }));
autoplay.push(frameAndCut('f-s', { axis: 's', line: 'obliqua', t0: 0.8, k: 0.05, win: 1.5 }, {
  sliders: { k: { max: 3 } }, view: { ghost: true, from: -PI },
  step: (dt, s) => { s.t0 = (s.t0 + dt) % (2 * PI); } }));

autoplay.push(frameAndCut('f-v-dritta', { axis: 'v', line: 'dritta', t0: 0.8, k: 0 }, {
  between: true, view: { orange: true, heights: true } }));
frameAndCut('f-v-uovo', { axis: 'v', line: 'obliqua', t0: 0, k: 0.2 }, {
  between: true, view: { orange: true, ghost: true, from: -2 * PI } });
// Più risposte una accanto all'altra: sopra il cerchio, sotto la linea del tempo.
function compare(id, axes, { view, ...opts }) {
  const cs = axes.map(([, n]) => [canvas(n + ', la circonferenza'), canvas(n + ', la linea del tempo')]);
  return figure(id, { ...opts,
    body: [el('div', { className: axes.length > 2 ? 'two three' : 'two' }, ...cs.map((c, i) => el('div', {}, el('div', { className: 'title', textContent: axes[i][1] }), ...c)))],
    draw: s => cs.forEach(([a, b], i) => {
      const o = { ...s, ...view, axis: axes[i][0], ghost: true, orange: true, band: axes[i][0] === 'h' };
      drawFrame(a, o); drawCut(b, o);
    }) });
}
compare('f-confronto', [['h', 'Seconda risposta: altezza h'], ['v', 'Terza risposta: altezza v']], { state: { line: 'obliqua', t0: PI / 2, k: 0.2 }, view: { span: PI } });
autoplay.push(frameAndCut('f-v', { axis: 'v', line: 'obliqua', t0: 0, k: 0.2, win: 1.5 }, {
  sliders: { k: {} }, view: { ghost: true, from: -PI },
  step: (dt, s) => { s.t0 = (s.t0 + dt) % (2 * PI); } }));

// Tenet: metà linea va avanti e metà indietro, dal centro del grafico fino ai bordi, cioè un giro intero.
autoplay.push(compare('f-tenet', [['h', 'Altezza h'], ['v', 'Altezza v']], {
  state: { line: 'meta', t0: 0, k: calm ? 1 : 0, time: 0 }, view: { from: -2 * PI },
  step: (dt, s) => { s.time = (s.time + dt) % (2 * PI + 1); s.k = Math.max(0, s.time - 1); } }));   // un secondo di pausa quando si ricongiungono
autoplay.push(frameAndCut('f-rumore', { axis: 'v', line: 'rumore', t0: 0.8, k: 0.3 }, {
  sliders: { k: { text: 'Intensità k', max: 2 } }, view: { orange: true, ghost: true, from: -PI },
  step: (dt, s) => { s.t0 = (s.t0 + dt) % (2 * PI); } }));

{
  const { a, b, body } = pair();
  const radios = (legend, name, options, onpick) => el('fieldset', { className: 'choices' }, el('legend', { textContent: legend }),
    ...options.map(([value, text], i) => el('label', {},
      el('input', { type: 'radio', name, value, defaultChecked: value === (name === 'linea' ? 'obliqua' : 'h'), autocomplete: 'off', onchange: () => onpick(value) }), text)));
  const formula = el('div', { className: 'formula' });
  const FLAT = {   // cosa vuol dire una linea orizzontale, per ogni asse
    s: 's fisso: un punto solo della circonferenza, in tutti gli istanti',
    h: 'h fissa: tutti i punti che prima o poi passano a quell\'altezza',
    v: 'v fissa: due punti della circonferenza, in tutti gli istanti',
  };
  const TOP = { s: PI, h: 2, v: 1 }, HI = { s: PI, h: 2.2, v: 1.25 };   // altezza massima della linea orizzontale e bordo del grafico
  const state = { axis: 'h', line: 'obliqua', t0: 0.8, k: 1, win: 2, level: PI, angle: 20, noise: 0.6, trail: false, noisy: false };
  const check = (key, text) => el('label', {}, el('input', { type: 'checkbox', autocomplete: 'off', onchange: e => { state[key] = e.target.checked; sync(); } }), text);
  const trail = check('trail', 'Scia');
  const f = figure('f-finale', {
    state, slidersFirst: true, sliders: { t0: TURN, k: { text: 'Intensità k' }, level: {}, angle: {}, win: {}, noise: {} },
    step: (dt, s) => {
      const top = TOP[s.axis];
      if (s.line === 'orizzontale') { s.level -= dt * 2 * top / 7; if (s.level < -top) s.level = top; }
      else if (s.line === 'ruota') s.angle = (s.angle + dt * 45 / PI) % 180;
      else s.t0 = (s.t0 + dt) % (2 * PI);
    },
    body: [
      radios('Asse verticale', 'asse', [['s', 'srotolamento s'], ['h', 'altezza h'], ['v', 'altezza dal centro v']], v => { state.axis = v; pick(); }),
      radios('Linea', 'linea', [['dritta', 'dritta'], ['obliqua', 'obliqua'], ['orizzontale', 'orizzontale che scende'], ['ruota', 'che ruota'],
        ['sinusoide', 'sinusoide'], ['meta', 'Tenet']], v => { state.line = v; pick(); }),
      el('div', { className: 'choices' }, trail, check('noisy', 'Rumore')), formula, ...body],
    draw: s => {
      const base = { axis: s.axis, from: -PI, orange: true, band: s.axis === 'h' };
      if (s.line === 'orizzontale' || s.line === 'ruota') {
        const flat = s.line === 'orizzontale', t0 = PI;   // il centro del grafico
        // La linea che ruota va da un bordo all'altro del grafico.
        const hi = HI[s.axis], w = Math.sin(s.angle * PI / 180), v = Math.cos(s.angle * PI / 180) * b.clientWidth / b.clientHeight, m = Math.max(Math.abs(w), Math.abs(v));
        const seg = { t: t0, hi, noise: s.noisy ? s.noise : 0, ...(flat ? { dt: 2 * PI, u: s.level, du: 0 } : { dt: 2 * PI * w / m, u: 0, du: hi * v / m }) };
        const q = drawCut(b, { ...base, seg, ghost: !flat });
        const p = drawFrame(a, { t0, path: segPath(s.axis, seg), marks: false, orange: true, ghost: !flat });
        const marks = segMarks(s.axis, seg);
        for (const m of marks) badge(p.g, m.name, p.X(m.x), p.Y(m.y));
        badges(q.g, marks.map(m => ({ name: m.name, px: q.T(m.t), py: q.V(m.u) })));
        return;
      }
      jitter.amount = s.noise;
      const o = { ...s, ...base, line: s.line + (s.noisy ? '+' : ''), level: undefined, win: s.trail ? s.win : 0, ghost: !s.trail && (s.noisy || s.line !== 'dritta'), marks: !s.trail };
      drawFrame(a, o); drawCut(b, o);
    } });
  // Mostra solo i comandi che servono alla linea scelta.
  const sync = () => {
    const { axis, line } = state, cut = CUTS[axis][line], show = (e, on) => { for (const x of [e.lab, e.input, e.out]) x.hidden = !on; };
    trail.hidden = !cut;
    formula.textContent = cut ? cut.formula : line === 'ruota' ? 't = t₀ + k·' + axis + ', con k che cambia mentre la linea ruota' : FLAT[axis];
    if (state.noisy) formula.textContent += ' · più il rumore';
    show(f.inputs.t0, cut); show(f.inputs.win, cut && state.trail); show(f.inputs.noise, state.noisy); show(f.inputs.k, cut && cut.amt !== undefined);
    show(f.inputs.level, line === 'orizzontale'); show(f.inputs.angle, line === 'ruota');
    f.render();
  };
  const pick = () => {
    const cut = CUTS[state.axis][state.line], { k, level } = f.inputs, top = TOP[state.axis];
    state.k = cut && cut.amt || 0; state.level = top / 2;
    if (cut && cut.amt !== undefined) { k.input.min = cut.min; k.input.max = cut.max; }
    level.input.min = -top; level.input.max = top; level.d.sym = state.axis;
    sync();
  };
  autoplay.push(f);
  if (f.root) pick();
}

for (const f of autoplay) if (f.root) {
  f.toggle = el('button', { type: 'button', className: 'toggle', onclick: () => setPlaying(f, !f.playing) });
  f.root.prepend(f.toggle);
  setPlaying(f, !calm);
}
// Si animano solo le figure sullo schermo.
const seen = new IntersectionObserver(es => es.forEach(e => {
  const f = figures.find(f => f.root === e.target); f.visible = e.isIntersecting; if (f.visible) f.render();
}), { rootMargin: '100px' });
figures.forEach(f => { f.render(); seen.observe(f.root); });
addEventListener('resize', () => figures.forEach(f => f.render()));
let last = performance.now();
requestAnimationFrame(function loop(now) {
  const dt = Math.max(0, Math.min(0.05, (now - last) / 1000)); last = now;
  for (const f of autoplay) if (f.playing && f.visible) { f.step(dt, f.state, f); f.render(); }
  requestAnimationFrame(loop);
});
})();
</script>
