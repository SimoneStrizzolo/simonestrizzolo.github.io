---
layout: post
title: "La morte termica dell'universo"
author: "Simone Strizzolo"
categories: nerd
tags: [nerd, scienza, universo]
image: heath-death.png

---

> Tutto ciò che brucia, prima o poi si spegne. Anche l'universo.

L'universo si espande e, dal 1998, sappiamo che lo fa **sempre più in fretta**, spinto dall'**energia oscura** (circa il 70% di tutto ciò che esiste). Come finirà dipende proprio da lei. I finali sul tavolo sono cinque:

<div class="hd-chips">
  <div class="hd-chip hd-chip-win"><b>Big Freeze</b><span>espansione eterna, tutto si raffredda</span><em>il più probabile</em></div>
  <div class="hd-chip"><b>Big Rip</b><span>l'espansione strappa anche gli atomi</span></div>
  <div class="hd-chip"><b>Big Crunch</b><span>l'universo ricollassa su sé stesso</span></div>
  <div class="hd-chip"><b>Big Bounce</b><span>ricollassa e rimbalza in un nuovo ciclo</span></div>
  <div class="hd-chip"><b>Decadimento del vuoto</b><span>una bolla riscrive le leggi della fisica</span></div>
</div>

I dati (*Planck*, supernovae, oscillazioni acustiche barioniche) sono in ottimo accordo con una **costante cosmologica**, cioè con il primo scenario: la **morte termica**. È il secondo principio della termodinamica (**ΔS ≥ 0**) portato all'estremo: un giorno non resterà più nessun dislivello di energia da sfruttare, e senza dislivelli non succede più niente. Non un'esplosione, ma un lento, interminabile spegnimento.

*(Nota: nel 2025 DESI ha trovato indizi, non ancora conclusivi, che l'energia oscura si stia indebolendo. Se confermati, il finale potrebbe cambiare. Per ora seguiamo lo scenario standard.)*

Ecco come ci si arriva. Scorri verso il basso: **ogni passo non aggiunge anni, li moltiplica**.

<style>
.hd-chips { display:flex; flex-wrap:wrap; gap:8px; margin:18px 0 22px; }
.hd-chip { flex:1 1 150px; border:1px solid rgba(128,128,128,.35); border-radius:10px; padding:8px 10px; font-size:.85rem; line-height:1.3; position:relative; }
.hd-chip b { display:block; font-size:.95rem; }
.hd-chip span { opacity:.75; }
.hd-chip em { position:absolute; top:-9px; right:8px; font-style:normal; font-size:.65rem; text-transform:uppercase; letter-spacing:.08em; background:#ff8a3d; color:#1a0f08; padding:1px 6px; border-radius:6px; font-weight:700; }
.hd-chip-win { border-color:#ff8a3d; background:rgba(255,138,61,.12); }

.hd { --txt:#ece7f2; --dim:rgba(236,231,242,.68); color:var(--txt); border-radius:18px; margin:30px 0; overflow:hidden; line-height:1.45;
  background:linear-gradient(180deg,#3b1f1a 0%,#2a1726 14%,#1b1324 30%,#110d19 48%,#08070d 66%,#030305 82%,#000 100%); }
.hd-era { position:relative; padding:26px 18px 6px; }
.hd-era::before { content:""; position:absolute; inset:0; pointer-events:none; opacity:var(--stars,.6);
  background-image:
    radial-gradient(1.2px 1.2px at 12% 18%,#fff 60%,transparent 61%),
    radial-gradient(1px 1px at 68% 8%,#fff 60%,transparent 61%),
    radial-gradient(1.4px 1.4px at 84% 62%,#fff 60%,transparent 61%),
    radial-gradient(1px 1px at 33% 74%,#fff 60%,transparent 61%),
    radial-gradient(1px 1px at 52% 40%,#fff 60%,transparent 61%),
    radial-gradient(1.2px 1.2px at 92% 28%,#fff 60%,transparent 61%);
  background-size:160px 140px; }
.hd-era > * { position:relative; }
.hd-head { text-align:center; margin-bottom:22px; }
.hd-name { font-size:.72rem; letter-spacing:.24em; text-transform:uppercase; color:var(--c); font-weight:700; }
.hd-range { font-size:1.35rem; font-weight:700; margin-top:2px; }
.hd-sub { font-size:.85rem; color:var(--dim); margin-top:2px; }
.hd-light { width:140px; height:4px; border-radius:3px; margin:10px auto 0; background:linear-gradient(90deg,var(--c) var(--l),rgba(255,255,255,.1) var(--l)); }
.hd-light-lbl { font-size:.62rem; letter-spacing:.14em; text-transform:uppercase; color:var(--dim); margin-top:4px; }

.hd-track { position:relative; padding-left:58px; }
.hd-track::before { content:""; position:absolute; left:22px; top:8px; bottom:14px; width:2px; background:linear-gradient(180deg,var(--c),rgba(255,255,255,.12)); }
.hd-ev { position:relative; margin-bottom:24px; }
.hd-orb { position:absolute; left:-58px; top:-2px; width:46px; height:46px; display:flex; align-items:center; justify-content:center; }
.hd-orb span { display:block; border-radius:50%; width:var(--s,22px); height:var(--s,22px); background:var(--o,#fff); box-shadow:0 0 var(--g,0) var(--o,#fff); }
.hd-when { font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace; font-size:1.1rem; font-weight:700; color:#fff; }
.hd-when sup { font-size:.72em; }
.hd-what { font-weight:700; margin-top:1px; }
.hd-why { font-size:.86rem; color:var(--dim); margin-top:2px; }
.hd-here { display:inline-block; margin-left:8px; font-family:inherit; font-size:.62rem; letter-spacing:.12em; background:#ffb43d; color:#2a1405; padding:2px 7px; border-radius:6px; vertical-align:middle; }
.hd-tag { display:inline-block; font-size:.62rem; letter-spacing:.1em; text-transform:uppercase; border:1px solid currentColor; border-radius:5px; padding:0 5px; margin-left:6px; opacity:.8; vertical-align:middle; }

/* orbs */
.o-sun   { --o:#ffb43d; --s:28px; --g:18px; }
.o-merge { --o:#ff6a3d; --s:24px; --g:12px; }
.o-gal   { --o:#f3c58a; --s:30px; --g:10px; }
.hd-orb .o-gal { border-radius:50%/35%; transform:rotate(-25deg); background:radial-gradient(ellipse,#fff2d6 0 15%,#f3c58a 35%,rgba(243,197,138,0) 70%); box-shadow:none; }
.o-red   { --o:#e8323c; --s:16px; --g:8px; }
.o-black { --o:#26232c; --s:22px; }
.hd-orb .o-black { border:1px solid #5a5562; }
.o-spark { --o:#fff; --s:6px; --g:10px; }
.hd-orb .o-galfade { width:30px; height:30px; border-radius:50%; background:radial-gradient(circle,rgba(243,197,138,.25) 0 20%,transparent 60%); box-shadow:none; outline:1px dashed rgba(255,255,255,.25); outline-offset:-4px; }
.o-proton { --o:#7fb2ff; --s:18px; --g:14px; }
.o-bh    { --o:#000; }
.hd-orb .o-bh { box-shadow:0 0 0 2px #ff8a3d,0 0 14px 3px rgba(255,138,61,.6); }
.o-bh-s  { --s:12px; } .o-bh-m { --s:20px; } .o-bh-l { --s:30px; }
.o-dust  { --o:#8fa7c9; --s:4px; --g:6px; }
.o-liquid{ --o:#6ec6c0; --s:20px; --g:6px; }
.hd-orb .o-liquid { border-radius:50% 50% 46% 54%/60% 60% 40% 40%; }
.o-iron  { --o:#9aa0a8; --s:22px; }
.hd-orb .o-iron { background:radial-gradient(circle at 35% 30%,#e3e6ea,#8a9098 45%,#4d5259); }
.o-pos   { --o:#c7a6ff; --s:5px; --g:6px; }

/* bivio */
.hd-fork-node { margin:4px 0 0; border:1px solid rgba(127,178,255,.55); background:rgba(127,178,255,.08); border-radius:14px; padding:14px 16px; text-align:center; }
.hd-fork-node .hd-when { color:#a9caff; }
.hd-split { height:22px; margin:0 25%; border:2px solid rgba(255,255,255,.28); border-bottom:none; border-radius:16px 16px 0 0; }
.hd-stem { width:2px; height:18px; margin:0 auto; background:rgba(255,255,255,.28); }
.hd-join { height:22px; margin:0 25%; border:2px solid rgba(255,255,255,.28); border-top:none; border-radius:0 0 16px 16px; }
.hd-fork { display:grid; grid-template-columns:1fr 1fr; gap:14px; }
.hd-lane { border-top:3px solid var(--lc); border-radius:12px; background:rgba(255,255,255,.035); padding:10px 12px 2px; }
.hd-lane-h { font-size:.7rem; letter-spacing:.12em; text-transform:uppercase; color:var(--lc); font-weight:700; margin-bottom:10px; }
.hd-lane .hd-ev { margin-bottom:16px; }
.hd-lane .hd-orb { position:static; width:auto; height:auto; justify-content:flex-start; margin-bottom:6px; }
.hd-lane .hd-when { font-size:1rem; }
.hd-lane .hd-why { font-size:.8rem; }
.lane-a { --lc:#7fb2ff; }
.lane-b { --lc:#d9934f; }

.hd-note { border-left:2px solid var(--c); padding:6px 0 6px 12px; margin:0 0 22px; font-size:.86rem; color:var(--dim); }
.hd-note b { color:var(--txt); }
.hd-scale { margin:6px 0 14px; font-size:.78rem; color:var(--dim); font-style:italic; }

.hd-end { text-align:center; padding:40px 20px 46px; }
.hd-end-dot { width:8px; height:8px; border-radius:50%; margin:0 auto 22px; background:#fff; opacity:.18; box-shadow:0 0 30px 8px rgba(255,255,255,.06); }
.hd-end .hd-name { --c:rgba(236,231,242,.5); }
.hd-temp { font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace; font-size:2.6rem; font-weight:700; letter-spacing:-.02em; margin:6px 0; color:#fff; }
.hd-temp sup { font-size:.45em; }
.hd-end .hd-why { max-width:440px; margin:0 auto; font-size:.92rem; }
.hd-fin { margin-top:26px; font-size:.78rem; letter-spacing:.3em; text-transform:uppercase; color:rgba(236,231,242,.35); }
.hd-after { margin:28px auto 0; max-width:440px; font-size:.78rem; color:rgba(236,231,242,.4); }

.hd-sources { font-size:.8rem; opacity:.85; margin-top:28px; }
.hd-sources summary { cursor:pointer; font-weight:700; }
.hd-sources ol { margin-top:8px; padding-left:20px; }
.hd-sources li { margin-bottom:4px; }

@media (max-width:480px) {
  .hd-era { padding:22px 12px 4px; }
  .hd-fork { gap:8px; }
  .hd-lane { padding:8px 8px 0; }
  .hd-lane-h { font-size:.62rem; letter-spacing:.06em; }
  .hd-lane .hd-when { font-size:.9rem; }
  .hd-lane .hd-what { font-size:.9rem; }
  .hd-lane .hd-why { font-size:.76rem; }
  .hd-temp { font-size:2.1rem; }
}
</style>

<div class="hd">
<div class="hd-era" style="--c:#ffb43d; --stars:.7;">
  <div class="hd-head">
    <div class="hd-name">Era stellifera</div>
    <div class="hd-range">10<sup>6</sup> → 10<sup>14</sup> anni</div>
    <div class="hd-sub">Le galassie hanno ancora gas per fare nuove stelle</div>
    <div class="hd-light" style="--l:100%;"></div>
    <div class="hd-light-lbl">luce nell'universo</div>
  </div>
  <div class="hd-track">
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-sun"></span></div>
      <div class="hd-when">1,38 × 10<sup>10</sup> <span class="hd-here">SEI QUI</span></div>
      <div class="hd-what">Oggi</div>
      <div class="hd-why">Siamo nel pieno dell'era delle stelle. Nessuna nana rossa si è ancora spenta: l'universo è troppo giovane.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-merge"></span></div>
      <div class="hd-when">+5 × 10<sup>9</sup></div>
      <div class="hd-what">Il Sole si spegne, nasce Milkdromeda</div>
      <div class="hd-why">Il Sole diventa una gigante rossa e poi una nana bianca. La Via Lattea si fonde con Andromeda.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-gal"></span></div>
      <div class="hd-when">~10<sup>11</sup> – 10<sup>12</sup></div>
      <div class="hd-what">Soli nel buio</div>
      <div class="hd-why">Il Gruppo Locale diventa un'unica galassia. Tutte le altre scivolano oltre l'orizzonte: un astronomo del futuro vedrebbe solo la propria.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-red"></span></div>
      <div class="hd-when">~10<sup>12</sup> – 10<sup>14</sup></div>
      <div class="hd-what">Le ultime stelle</div>
      <div class="hd-why">Il gas finisce. Si spengono le nane rosse, le stelle più parsimoniose: vivono fino a mille volte l'età attuale dell'universo.</div>
    </div>
  </div>
</div>
<div class="hd-era" style="--c:#c9c3d6; --stars:.35;">
  <div class="hd-head">
    <div class="hd-name">Era degenere</div>
    <div class="hd-range">10<sup>14</sup> → 10<sup>40</sup> anni</div>
    <div class="hd-sub">Restano solo cadaveri stellari</div>
    <div class="hd-light" style="--l:6%;"></div>
    <div class="hd-light-lbl">luce nell'universo</div>
  </div>
  <div class="hd-track">
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-black"></span></div>
      <div class="hd-when">~10<sup>15</sup></div>
      <div class="hd-what">Nane nere</div>
      <div class="hd-why">Le nane bianche esauriscono il calore: sfere fredde, solide, invisibili. Gli incontri ravvicinati tra stelle strappano i pianeti alle loro orbite.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-spark"></span></div>
      <div class="hd-when">qua e là</div>
      <div class="hd-what">Ultime scintille</div>
      <div class="hd-why">Due nane brune si scontrano e accendono una piccola stella. Due nane bianche si fondono, superano 1,44 masse solari ed esplodono in supernova.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-galfade"></span></div>
      <div class="hd-when">~10<sup>19</sup> – 10<sup>20</sup></div>
      <div class="hd-what">Le galassie evaporano</div>
      <div class="hd-why">La gravità le smonta: il 90% dei resti stellari viene scagliato nello spazio, il 10% precipita nel buco nero centrale.</div>
    </div>
  </div>
  <div class="hd-fork-node">
    <div class="hd-name" style="--c:#7fb2ff;">Il grande bivio</div>
    <div class="hd-when">&gt; 2,4 × 10<sup>34</sup></div>
    <div class="hd-what">Il protone decade?</div>
    <div class="hd-why">Non l'abbiamo mai visto succedere (Super-Kamiokande), ma molte teorie di grande unificazione lo prevedono. Da qui il futuro si sdoppia.</div>
  </div>
  <div class="hd-stem"></div>
  <div class="hd-split"></div>
  <div class="hd-fork">
    <div class="hd-lane lane-a">
      <div class="hd-lane-h">A · Sì, decade</div>
      <div class="hd-ev">
        <div class="hd-orb"><span class="o-dust"></span></div>
        <div class="hd-when">~10<sup>34</sup> – 10<sup>40</sup></div>
        <div class="hd-what">La materia svanisce</div>
        <div class="hd-why">Nane nere, pianeti e polvere si consumano dall'interno. Restano fotoni, neutrini, elettroni, positroni… e i buchi neri.</div>
      </div>
    </div>
    <div class="hd-lane lane-b">
      <div class="hd-lane-h">B · No, è stabile</div>
      <div class="hd-ev">
        <div class="hd-orb"><span class="o-liquid"></span></div>
        <div class="hd-when">~10<sup>65</sup></div>
        <div class="hd-what">La roccia scorre</div>
        <div class="hd-why">Per tunneling quantistico ogni solido si comporta come un liquido viscosissimo e diventa una sfera perfetta.</div>
      </div>
    </div>
  </div>
  <div class="hd-join"></div>
  <div class="hd-stem"></div>
</div>
<div class="hd-era" style="--c:#ff8a3d; --stars:.15;">
  <div class="hd-head">
    <div class="hd-name">Era dei buchi neri</div>
    <div class="hd-range">10<sup>40</sup> → 10<sup>100</sup> anni</div>
    <div class="hd-sub">In entrambi i futuri</div>
    <div class="hd-light" style="--l:1%;"></div>
    <div class="hd-light-lbl">luce nell'universo</div>
  </div>
  <div class="hd-note"><b>I buchi neri evaporano</b> (Hawking, 1974). Più sono grandi, più sono freddi e più vivono: il tempo cresce con il <b>cubo della massa</b>. Oggi sono tutti più freddi della radiazione cosmica di fondo (2,7 K), quindi per ora ingrassano.</div>
  <div class="hd-track">
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-bh o-bh-s"></span></div>
      <div class="hd-when">~10<sup>67</sup></div>
      <div class="hd-what">Buchi neri stellari</div>
      <div class="hd-why">Da 1 a 10 masse solari: sono i primi a sparire.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-bh o-bh-m"></span></div>
      <div class="hd-when">~10<sup>85</sup> – 10<sup>94</sup></div>
      <div class="hd-what">Buchi neri supermassicci</div>
      <div class="hd-why">Come Sgr A* al centro della Via Lattea o M87*: milioni o miliardi di masse solari.</div>
    </div>
    <div class="hd-ev">
      <div class="hd-orb"><span class="o-bh o-bh-l"></span></div>
      <div class="hd-when">~10<sup>100</sup> – 10<sup>106</sup></div>
      <div class="hd-what">Gli ultimi giganti</div>
      <div class="hd-why">Un <i>googol</i> di anni. Ogni buco nero si scalda mentre si consuma e finisce, forse, in un ultimo lampo. Come, non lo sappiamo ancora.</div>
    </div>
  </div>
  <div class="hd-stem"></div>
  <div class="hd-split"></div>
  <div class="hd-fork">
    <div class="hd-lane lane-a">
      <div class="hd-lane-h">A · Era oscura</div>
      <div class="hd-ev">
        <div class="hd-orb"><span class="o-pos"></span></div>
        <div class="hd-when">~10<sup>140</sup></div>
        <div class="hd-what">Atomi giganti</div>
        <div class="hd-why">Elettroni e positroni formano "atomi" di positronio più grandi dell'universo osservabile di oggi, poi si annichilano in luce.</div>
      </div>
    </div>
    <div class="hd-lane lane-b">
      <div class="hd-lane-h">B · Era del ferro <span class="hd-tag">speculativa</span></div>
      <div class="hd-ev">
        <div class="hd-orb"><span class="o-iron"></span></div>
        <div class="hd-when">~10<sup>1500</sup></div>
        <div class="hd-what">Stelle di ferro</div>
        <div class="hd-why">Fusione a freddo per tunneling: tutta la materia diventa ferro-56, in sfere fredde.</div>
      </div>
      <div class="hd-ev">
        <div class="hd-orb"><span class="o-bh o-bh-s"></span></div>
        <div class="hd-when">10<sup>10<sup>26</sup></sup> – 10<sup>10<sup>76</sup></sup></div>
        <div class="hd-what">Il collasso finale</div>
        <div class="hd-why">Le stelle di ferro collassano in stelle di neutroni o buchi neri, che poi evaporano.</div>
      </div>
      <div class="hd-scale">10<sup>10<sup>26</sup></sup> ha 10<sup>26</sup> cifre: per scriverlo servirebbero più atomi di quanti ne contenga la Terra.</div>
    </div>
  </div>
  <div class="hd-join"></div>
  <div class="hd-stem"></div>
</div>
<div class="hd-era hd-end" style="--stars:0;">
  <div class="hd-end-dot"></div>
  <div class="hd-name">Lo stato finale</div>
  <div class="hd-temp">~10<sup>−30</sup> K</div>
  <div class="hd-why">Uno <b>spazio di de Sitter</b>: vuoto, freddissimo, in espansione esponenziale. Lo zero assoluto non si raggiunge mai, ma non resta più nessun dislivello da sfruttare. Entropia massima.</div>
  <div class="hd-fin">morte termica</div>
  <div class="hd-after">E dopo? In un tempo infinito anche l'improbabile accade: ricorrenze di Poincaré (~10<sup>10<sup>10<sup>56</sup></sup></sup> anni), cervelli di Boltzmann, nuovi universi da una fluttuazione. Qui la fisica sconfina nella filosofia.</div>
</div>
</div>

<details class="hd-sources">
  <summary>Fonti e approfondimenti</summary>
  <ol>
    <li>F. C. Adams, G. Laughlin (1997). <i>A dying universe: the long-term fate and evolution of astrophysical objects</i>. Rev. Mod. Phys. 69, 337. La fonte classica delle "ere" dell'universo.</li>
    <li>F. J. Dyson (1979). <i>Time without end: Physics and biology in an open universe</i>. Rev. Mod. Phys. 51, 447. Stelle di ferro e tunneling.</li>
    <li>S. W. Hawking (1975). <i>Particle creation by black holes</i>. Commun. Math. Phys. 43, 199.</li>
    <li>G. W. Gibbons, S. W. Hawking (1977). <i>Cosmological event horizons, thermodynamics, and particle creation</i>. Phys. Rev. D 15, 2738.</li>
    <li>Planck Collaboration (2020). <i>Planck 2018 results. VI. Cosmological parameters</i>. A&amp;A 641, A6.</li>
    <li>DESI Collaboration (2024–2025). Risultati cosmologici DR1 e DR2 sulle oscillazioni acustiche barioniche.</li>
    <li>Super-Kamiokande Collaboration. Ricerche del decadimento del protone (<i>p</i> → <i>e</i>⁺ <i>π</i>⁰).</li>
    <li>Wikipedia (EN): <a href="https://en.wikipedia.org/wiki/Heat_death_of_the_universe">Heat death of the universe</a> e <a href="https://en.wikipedia.org/wiki/Future_of_an_expanding_universe">Future of an expanding universe</a>.</li>
    <li>Video di partenza: <a href="https://youtu.be/FgnjdW-x7mQ">1</a>, <a href="https://youtu.be/XU1ebQOSVHA">2</a>.</li>
  </ol>
</details>
