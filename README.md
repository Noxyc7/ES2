<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grand Est · Mix Énergétique · 2026</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:ital,wght@0,300;0,400;0,500;0,600;1,400&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="deck">

<div class="slide active" id="s1">
<div class="s-wrap">

  <div class="topbar">
    <div>
      <div class="tb-eyebrow">I · Analyse des caractéristiques · Oral ES Physique 2026</div>
      <div class="tb-title">Grand <em>Est</em> · Mix Énergétique · <em>15 janvier 2026</em></div>
    </div>
    <div class="tb-right">
      <div class="nav-pip on" onclick="goTo(0)"></div>
      <div class="nav-pip" onclick="goTo(1)"></div>
      <button class="nav-btn" onclick="goTo(1)">Slide 2 →</button>
    </div>
  </div>

  <div class="stat-strip">
    <div class="stat"><div class="stat-n">5,56M</div><div class="stat-l">Habitants</div></div>
    <div class="stat"><div class="stat-n">8</div><div class="stat-l">Réacteurs · 3 centrales</div></div>
    <div class="stat"><div class="stat-n">4</div><div class="stat-l">Pays frontaliers</div></div>
    <div class="stat hi-gold"><div class="stat-n">5 388 MW</div><div class="stat-l">Consommation Grand Est</div></div>
    <div class="stat hi-gold"><div class="stat-n">12 360 MW</div><div class="stat-l">Production totale</div></div>
    <div class="stat hi-teal"><div class="stat-n">+6 738 MW</div><div class="stat-l">Exportations nettes</div></div>
  </div>

  <div class="hdiv"></div>

  <div class="s1-body">

    <!-- ── MÉTÉO : span col 1+2, row 1 ── -->
    <div class="area-meteo">
      <div class="card">
        <div class="chrome">
          <div class="chrome-dots"><div class="cd cd-r"></div><div class="cd cd-y"></div><div class="cd cd-g"></div></div>
          <div class="chrome-url">infoclimat.fr · Strasbourg · Jeudi 15 janvier 2026</div>
          <div class="chrome-tag">Météo France</div>
        </div>
        <div style="overflow:hidden"><img src="meteo.png" alt="Météo · Strasbourg · 15 jan. 2026" style="width:100%;height:auto;display:block">
          <div class="cap-label">Météo · Strasbourg · 15 jan. 2026</div>
          <div class="cap-body">T° <strong>6,7–11,3 °C</strong> · Vent <strong>40 km/h</strong> · Pluie <strong>0 mm</strong> · Ciel couvert → <strong>solaire 0%</strong> · forte demande chauffage · éolien partiel</div>
        </div>
      </div>
    </div>

    <!-- ── GAUCHE BAS : mix bars + export, col 1 row 2 ── -->
    <div class="area-left-bot">
      <div class="mix-inner">
        <div class="mix-head">Mix par filière · 23h45</div>
        <div class="bars">
          <div class="bar-row">
            <div class="bar-lbl">Nucléaire</div>
            <div class="bar-track"><div class="bar-fill" style="width:64%;background:linear-gradient(90deg,#2fe4c0,#1abf9e)"><span class="bar-pct">64%</span></div></div>
            <div class="bar-val" style="color:var(--c-teal)">8 711 MW</div>
          </div>
          <div class="bar-row">
            <div class="bar-lbl">Éolien</div>
            <div class="bar-track"><div class="bar-fill" style="width:29%;background:linear-gradient(90deg,#5ab4ff,#3d8fe0)"><span class="bar-pct">29%</span></div></div>
            <div class="bar-val" style="color:var(--c-blue)">3 896 MW</div>
          </div>
          <div class="bar-row">
            <div class="bar-lbl">Hydraulique</div>
            <div class="bar-track"><div class="bar-fill" style="width:5%;background:linear-gradient(90deg,#f4c430,#c99d0f)"></div></div>
            <div class="bar-val" style="color:var(--c-gold)">636 MW · 5%</div>
          </div>
          <div class="bar-row">
            <div class="bar-lbl">Bioénergies</div>
            <div class="bar-track"><div class="bar-fill" style="width:1.4%;background:#4db87a"></div></div>
            <div class="bar-val" style="color:var(--c-low)">175 MW · 1%</div>
          </div>
          <div class="bar-row">
            <div class="bar-lbl">Thermique</div>
            <div class="bar-track"><div class="bar-fill" style="width:1.3%;background:var(--c-red)"></div></div>
            <div class="bar-val" style="color:var(--c-low)">166 MW · 1%</div>
          </div>
          <div class="bar-row">
            <div class="bar-lbl">Solaire</div>
            <div class="bar-track"></div>
            <div class="bar-val" style="color:var(--c-red)">0 MW · 0%</div>
          </div>
        </div>
      </div>

      <div class="export-box">
        <div class="export-n">+6 738 MW</div>
        <div class="export-desc">Exportations nettes · toute la journée<br><strong>Île-de-France · Allemagne · Belgique · Luxembourg</strong></div>
        <div class="tags">
          <span class="tag tag-teal">Bas carbone</span>
          <span class="tag tag-blue">Éolien 29%</span>
          <span class="tag tag-red">Solaire 0%</span>
          <span class="tag tag-gold">Hub européen</span>
        </div>
      </div>
    </div>

    <!-- ── DIFF : col 2 row 2 ── -->
    <div class="area-diff">
      <div class="card card-fill">
        <div class="chrome">
          <div class="chrome-dots"><div class="cd cd-r"></div><div class="cd cd-y"></div><div class="cd cd-g"></div></div>
          <div class="chrome-url">rte-france.com/eco2mix · Grand Est · Mix de production par filière · 15 jan. 2026</div>
          <div class="chrome-tag">éCO2mix RTE</div>
        </div>
        <div class="img-wrap"><img src="diff.png" alt="Mix par filière" style="width:100%;height:auto;display:block"></div>
        <div class="cap">
          <div class="cap-label">Mix de production · filières empilées · 24h</div>
          <div class="cap-body"><em>Nucléaire 64%</em> (jaune, 8 711 MW) · Éolien 29% · Hydraulique 5% · <strong>Solaire 0%</strong>. Couche jaune dominante et constante toute la journée.</div>
        </div>
      </div>
    </div>

    <!-- ── CONSO : col 3, rows 1+2 ── -->
    <div class="area-conso">

      <div class="card card-fill">
        <div class="chrome">
          <div class="chrome-dots"><div class="cd cd-r"></div><div class="cd cd-y"></div><div class="cd cd-g"></div></div>
          <div class="chrome-url">rte-france.com/eco2mix · Consommation vs Production · 15 jan. 2026</div>
          <div class="chrome-tag">éCO2mix RTE</div>
        </div>
        <div class="img-wrap"><img src="conso_ro.png" alt=" Production vs Consommation" style="width:100%;height:auto;display:block"></div>
        <div class="cap">
          <div class="cap-label">Production vs Consommation</div>
          <div class="cap-body"><strong>Production ~12 360 MW</strong> ≈ 2× <strong>consommation ~5 196 MW</strong> → Grand Est <em>exportateur net massif</em>.</div>
        </div>
      </div>

      <div class="card card-fill">
        <div class="chrome">
          <div class="chrome-dots"><div class="cd cd-r"></div><div class="cd cd-y"></div><div class="cd cd-g"></div></div>
          <div class="chrome-url">rte-france.com/eco2mix · Flux sortants · Exportations nettes · 15 jan. 2026</div>
          <div class="chrome-tag">éCO2mix RTE</div>
        </div>
        <div class="img-wrap"><img src="conso_r.png" alt="Flux sortants" style="width:100%;height:auto;display:block"></div>
        <div class="cap">
          <div class="cap-label">Flux sortants · exportations nettes</div>
          <div class="cap-body">Zone verte <strong>+6 738 MW</strong> constante sur 24h. L'Allemagne ferme ses centrales et dépend de ce surplus nucléaire.</div>
        </div>
      </div>

    </div>

  </div><!-- /s1-body -->

  <div class="hdiv"></div>
  <div class="ftrbar">
    <div class="ftr-src">Sources : éCO2mix RTE · Météo France / Infoclimat · INSEE</div>
    <div class="ftr-pg">1 / 2 · ← → pour naviguer</div>
  </div>

</div>
</div><!-- /slide1 -->

<div class="slide" id="s2">
<div class="s-wrap">

  <div class="topbar">
    <div>
      <div class="tb-eyebrow">II · Bilan · Enjeu environnemental · Conclusion</div>
      <div class="tb-title">Avantages · Inconvénients · <em>CIGÉO</em> · Conclusion</div>
    </div>
    <div class="tb-right">
      <div class="nav-pip" onclick="goTo(0)"></div>
      <div class="nav-pip on" onclick="goTo(1)"></div>
      <button class="nav-btn" onclick="goTo(0)">← Slide 1</button>
    </div>
  </div>

  <div class="hdiv"></div>

  <div class="s2-body">

    <div class="s2-col">
      <div class="list-box ok">
        <div class="list-head">✓ Avantages</div>
        <div class="list-item"><span class="li-dot">◆</span>Électricité bas carbone — favorable au climat</div>
        <div class="list-item"><span class="li-dot">◆</span>Région très exportatrice : Île-de-France, Allemagne, Belgique</div>
        <div class="list-item"><span class="li-dot">◆</span>Puissance de base constante et fiable (nucléaire)</div>
        <div class="list-item"><span class="li-dot">◆</span>2e région éolienne · Top 3 industriel · 10% VA nationale</div>
      </div>
      <div class="list-box ko">
        <div class="list-head">✗ Inconvénients</div>
        <div class="list-item"><span class="li-dot">◆</span>Déchets radioactifs — problème non résolu à long terme</div>
        <div class="list-item"><span class="li-dot">◆</span>Dépendance à une seule source d'énergie</div>
        <div class="list-item"><span class="li-dot">◆</span>Fermeture Fessenheim 2020 → ~2 000 emplois perdus</div>
        <div class="list-item"><span class="li-dot">◆</span>Stockage de l'énergie insuffisant</div>
      </div>
      <div style="display:flex;gap:8px;flex:1;min-height:0;overflow:hidden">
        <div class="map-card">
          <div class="map-head">DREAL · Réseau hydro Grand Est</div>
          <div style="flex:1;overflow:hidden;display:flex;align-items:flex-start"><img class="map-img" src="carte2.png" alt="Grand Est"></div>
        </div>
        <div class="map-card">
          <div class="map-head">Sandre · Position nationale</div>
          <div style="flex:1;overflow:hidden;display:flex;align-items:flex-start"><img class="map-img" src="carte.png" alt=" Carte des rivières de la France"></div>
        </div>
      </div>
    </div>

    <div class="s2-col">
      <div class="cigeo-box">
        <div class="cigeo-eyebrow">Enjeu environnemental</div>
        <div><div class="cigeo-title">CIGÉO</div><div class="cigeo-sub">Bure · Meuse</div></div>
        <div class="depth-gauge">
          <div class="dg-sky"></div><div class="dg-ground"></div>
          <div class="dg-surf">🌿 Surface</div>
          <div class="dg-line"></div><div class="dg-arrow"></div>
          <div class="dg-depth">— 500 m</div>
        </div>
        <div class="cigeo-text">
          Stockage géologique profond pour déchets <strong>hautement actifs</strong> de toutes les centrales françaises.<br><br>
          Protection pendant <strong>des milliers d'années</strong>.<br><br>
          Très <em>controversé</em> : risques sur nappes phréatiques.
        </div>
        <div class="cigeo-list">
          Fessenheim · fermée 2020 :<br>
          · Déconstruction sécurisée<br>
          · Déchets gérés sur site<br>
          · Reconversion ~2 000 emplois<br>
          · Restauration écologique<br>
          → Défi inédit en France
        </div>
      </div>
    </div>

    <div class="s2-col">
      <div class="sum-row">
        <div class="sum"><div class="sum-n" style="color:var(--c-gold)">64%</div><div class="sum-l">Nucléaire</div></div>
        <div class="sum"><div class="sum-n" style="color:var(--c-teal)">+6 738</div><div class="sum-l">MW exportés</div></div>
        <div class="sum"><div class="sum-n" style="color:var(--c-red)">0%</div><div class="sum-l">Solaire hiver</div></div>
        <div class="sum"><div class="sum-n" style="color:var(--c-gold)">500 m</div><div class="sum-l">CIGÉO depth</div></div>
      </div>
      <div class="quote">« Les spécificités du Grand Est — un hiver froid et peu ensoleillé, une industrie lourde énergivore, une position frontalière stratégique — expliquent et justifient un mix très nucléarisé. Ce choix garantit une production massive, stable et bas carbone, mais pose des questions fondamentales sur les déchets radioactifs, la dépendance à une seule énergie et le risque industriel. »</div>
      <div class="open-q"><strong>Question ouverte :</strong> Dans un contexte de transition énergétique européenne, comment le Grand Est pourrait-il diversifier son mix tout en maintenant sa stabilité et son rôle exportateur vis-à-vis de ses voisins ?</div>
      <div class="src-card" style="margin-top:auto">
        <div class="src-label">Sources</div>
        <div class="src-body">éCO2mix RTE · Météo France · Infoclimat<br>DREAL Grand Est · Sandre EauFrance<br>INSEE · EDF · IRSN</div>
      </div>
    </div>

  </div>

  <div class="hdiv"></div>
  <div class="ftrbar">
    <div class="ftr-src">Oral ES Physique · Le Grand Est · Mix Énergétique · 2026</div>
    <div class="ftr-pg">2 / 2 · ← → pour naviguer</div>
  </div>

</div>
</div>

</div>
<script>
function goTo(n){document.querySelectorAll('.slide').forEach((s,i)=>s.classList.toggle('active',i===n))}
document.addEventListener('keydown',e=>{
  const cur=[...document.querySelectorAll('.slide')].findIndex(s=>s.classList.contains('active'));
  if(e.key==='ArrowRight'&&cur<1)goTo(1);
  if(e.key==='ArrowLeft'&&cur>0)goTo(0);
});
</script>
</body>
</html>
