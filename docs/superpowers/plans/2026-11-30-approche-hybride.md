# Wattou — approche hybride et expérience de faisabilité : plan d'implémentation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Répartir la consommation par appareil sans toucher au compteur, en combinant prises/IR,
une sonde de tension branchée sur une prise et les relevés de crédit — et le prouver d'abord sur le
simulateur, puis par une expérience de 2 semaines chez le fondateur.

**Architecture:** Une nouvelle source MQTT `sonde` (tension par période de 50 Hz + harmoniques) est
ingérée comme les autres. Un module `analysis/tension.py` détecte les événements de tension, les
étiquette grâce aux prises et aux commandes IR journalisées, et étalonne la résistance de la ligne
pour estimer leur puissance. Un module `analysis/hybride.py` équilibre les énergies sur le crédit,
avec une marge d'incertitude. Le worker choisit le mode hybride pour un foyer qui a une sonde et pas
de compteur. Le firmware de la sonde (PlatformIO) et les configurations ESPHome des appareils
servent l'expérience ; un outil d'analyse produit son rapport.

**Tech Stack:** existant (Python 3.12, FastAPI, SQLAlchemy async, aiomqtt, Expo) + numpy (FFT,
simulateur et analyse), PlatformIO (ESP32, framework Arduino, tests natifs Unity), ESPHome 2025.x.

**Spec:** `docs/superpowers/specs/2026-11-30-wattou-hybride-design.md` (complète
`docs/superpowers/specs/2026-11-23-wattou-poc-design.md`).

## Global Constraints

- Le mode actuel (compteur mesuré par pince) ne change pas : toute la logique hybride est activée
  seulement pour un foyer avec une sonde **et** sans `meter` (Task 7).
- Contrat MQTT : nouveau `kind: "sonde"`, topic `wattou/{foyer}/sonde/state`, payload
  `{"ts", "v_cycles": [50 floats], "freq", "thd", "h3", "h5", "h7"}`, une fois par seconde ;
  `v_cycles` = valeur efficace de chacune des 50 périodes de la seconde, en volts.
  Mêmes règles de validation que les autres états (`ts` ≥ 2024, pas de NaN), longueur 40 à 60.
- Toute valeur issue de l'analyse réseau est une **estimation** : l'API porte `estimated: true` et
  une marge `uncertainty` (fraction, ex. 0.12) ; l'app affiche « Estimation ± 12 % » et « ≈ ».
- Le signal hybride de fraude s'appelle `unexplained_load` et se formule comme un écart à vérifier,
  jamais comme une accusation.
- Valeurs de la spec : détection des appareils ≥ 500 W ; étiquetage à ±2 s d'une transition de prise,
  ±10 s d'une commande IR ; étalonnage = médiane glissante des 50 derniers R ; critères de
  l'expérience : rappel ≥ 80 %, ≤ 1 fausse détection/h, erreur médiane de puissance ≤ 25 %,
  énergie par appareil ≤ 20 % après équilibrage.
- Commits : Conventional Commits en français, sans ligne Co-Authored-By ni mention d'IA.

## Review Focus

1. **Coupure de courant pendant une mesure** : la sonde s'éteint aussi (elle est sur une prise) ;
   un trou dans `sonde_readings` ne doit créer ni événement fantôme ni énergie → test Task 5.
2. **Saut brutal de tension du réseau** (manœuvre CIE, voisin qui démarre une grosse charge) sans
   transition de prise : il ne doit pas être étiqueté comme un appareil du foyer → test Task 5.
3. **Aucun événement étiqueté encore** (premier jour, pas de prise) : pas de R, donc puissances
   inconnues ; l'API affiche « étalonnage en cours », sans planter ni inventer → tests Task 5 et 8.
4. **Crédit non relevé depuis longtemps** : l'équilibrage n'a pas d'ancre ; on affiche les
   estimations brutes avec une marge élargie au lieu d'un équilibrage faux → test Task 6.
5. **Estimations supérieures au décompte du compteur** (R surestimé) : réduction proportionnelle,
   jamais de part négative → test Task 6.

---

## Structure des fichiers

```
server/src/wattou/contract.py              + SondeState (copie conforme dans simulator/)
server/migrations/versions/0005_hybride.py sonde_readings, voltage_events, command_log, line_calibration
server/src/wattou/analysis/tension.py      paliers de tension, étiquetage, étalonnage, puissance
server/src/wattou/analysis/hybride.py      équilibrage sur le crédit, incertitude, écart inexpliqué
server/src/wattou/worker.py                + mode hybride
server/src/wattou/api/...                  + incertitude, résumé hybride
simulator/src/wattou_sim/reseau.py         tension du réseau, voisins, ligne R
simulator/src/wattou_sim/runner.py         + messages sonde (option --sonde, --sans-compteur)
mobile/src/...                             « ≈ », « Estimation ± X % », écran d'étalonnage
firmware/sonde/                            PlatformIO : DSP testé en natif + MQTT
firmware/esphome/                          prise Athom, émetteur IR clim, pince de référence
analyses/experience/                       rapport de l'expérience (metriques.py, rapport.py)
docs/experience-hybride.md                 protocole pour le fondateur
```

---

### Task 1: Contrat `sonde`

**Files:** Modify `server/src/wattou/contract.py`, `simulator/src/wattou_sim/contract.py` ;
Test `server/tests/test_contract_sonde.py`

**Interfaces:**
- Produces: `class SondeState(_State)`: `v_cycles: list[float]` (40 ≤ len ≤ 60, chaque valeur 0–400),
  `freq: float` (45–55), `thd: float` (0–1), `h3, h5, h7: float` (fractions du fondamental, 0–1).
  `Meta.kind` accepte `"sonde"`.

- [ ] **Step 1:** Tests : message valide accepté ; `v_cycles` de 10 valeurs refusé ; `freq` = 60 refusée ;
  NaN dans `v_cycles` refusé ; `Meta(kind="sonde")` accepté.
- [ ] **Step 2–4:** FAIL → implémenter dans les deux copies → PASS (`cd server && uv run pytest -q`).
- [ ] **Step 5:** Commit `feat(server): ajoute la sonde de tension au contrat MQTT`.

---

### Task 2: Simulateur — réseau, ligne et sonde

**Files:** Create `simulator/src/wattou_sim/reseau.py`, `simulator/tests/test_reseau.py` ;
Modify `simulator/src/wattou_sim/runner.py`, `simulator/src/wattou_sim/__main__.py`, `simulator/pyproject.toml` (numpy)

**Interfaces:**
- Produces: `Reseau(v_nominal=228.0, r_ligne=0.5, bruit_v=0.3, voisins_w_par_h=4.0, seed=1)` avec
  `tension(t: datetime, i_foyer_a: float) -> float` = tension du transformateur (dérive lente
  ± 6 V sur la journée + paliers des voisins de 300 à 2 000 W vus à travers une résistance commune
  de 0,05 Ω + bruit gaussien `bruit_v`) − `r_ligne × i_foyer_a`.
- Produces: `Runner(..., sonde: bool = False, sans_compteur: bool = False, reseau: Reseau | None)` :
  en mode sonde, publie chaque seconde `sonde/state` avec 50 valeurs `v_cycles` (le courant du foyer
  peut changer en cours de seconde : chaque période voit la puissance de son instant), `freq`
  50 ± 0,05, harmoniques plausibles (h3 augmente avec les charges électroniques du foyer et la clim).
  `sans_compteur` supprime les messages `meter`. Vérité terrain `truth.csv` inchangée.
- CLI : `--sonde`, `--sans-compteur`, `--r-ligne 0.5`, `--bruit-voisins 4.0`.

- [ ] **Step 1:** Tests : avec bruit et voisins nuls, une clim de 1 100 W fait baisser la tension de
  `0.5 × 1100/228 ≈ 2.41 V` (±0,05) ; le message `sonde` est valide (`SondeState`) ; `--sans-compteur`
  ne publie aucun `meter/state` ; voisins à 4/h produisent ~4 paliers/h non liés au foyer (±50 % sur 24 h) ;
  déterminisme par seed.
- [ ] **Step 2–4:** FAIL → implémenter → PASS (`cd simulator && uv run pytest -q`).
- [ ] **Step 5:** Commit `feat(simulator): simule la tension du réseau et la sonde`.

---

### Task 3: Stockage et ingestion des données hybrides

**Files:** Create `server/migrations/versions/0005_hybride.py` ; Modify `server/src/wattou/models.py`,
`server/src/wattou/repo.py`, `server/src/wattou/ingest.py` ; Test `server/tests/test_ingest_sonde.py`

**Interfaces:**
- Tables : `sonde_readings(foyer_id, ts, v_cycles float8[], freq, thd, h3, h5, h7, pk(foyer_id, ts))`
  (hypertable si TimescaleDB) ; `voltage_events(id, foyer_id, ts, dv, dh3, dh5, dh7, dp_w null,
  label null, source)` ; `command_log(id, foyer_id, device_id, ts, payload jsonb)` ;
  `line_calibration(foyer_id pk, ts, r_ohm, dispersion, n)`.
- Repo : `insert_sonde_batch(s, foyer_id, states)`, `sonde_cycles(s, foyer_id, start, end) ->
  list[tuple[datetime, float]]` (un point par période, horodaté à ts + k × 20 ms),
  `has_sonde(s, foyer_id) -> bool`, `has_meter(s, foyer_id) -> bool`, `log_command(...)`,
  `commands_between(...)`, `save_voltage_events(...)`, `get/set_line_calibration(...)`.
- Ingestion : `sonde/state` → `Batch` comme `meter` ; même rejet des messages invalides.

- [ ] **Step 1:** Tests : message sonde stocké et relu en 50 points datés ; message invalide ignoré sans
  arrêter le lot ; migration passe sur PostgreSQL simple et TimescaleDB (lancer la suite sur les deux,
  comme pour le déploiement Railway).
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(server): stocke les mesures de la sonde de tension`.

---

### Task 4: Journal des commandes envoyées aux appareils

**Files:** Modify `server/src/wattou/control.py`, `server/src/wattou/api/routes_devices.py`, `server/src/wattou/worker.py` ;
Test `server/tests/test_command_log.py`

**Interfaces:**
- `send_command(pub, foyer_id, device_id, cmd, session=None)` : si `session`, ajoute une ligne
  `command_log` au même horodatage que l'envoi. API, programmations (au moment où le serveur les publie)
  et règle crédit bas passent la session.
- Les programmations exécutées *dans l'appareil* ne passent pas par le serveur : l'état `ir_ac`
  reçu (changement de `mode`) est aussi journalisé comme événement IR par l'ingestion.

- [ ] **Step 1:** Tests : commande API → ligne de journal ; règle crédit bas → lignes de journal ;
  changement de mode clim reçu → ligne de journal `source="etat"`.
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(server): journalise les commandes envoyées aux appareils`.

---

### Task 5: Analyse de la tension — événements, étiquettes, étalonnage, puissance

**Files:** Create `server/src/wattou/analysis/tension.py`, `server/tests/analysis/test_tension.py`

**Interfaces:**
- `VoltageEvent(ts: datetime, dv: float, dh3: float, dh5: float, dh7: float)`.
- `detect_voltage_steps(cycles: list[tuple[datetime, float]], min_dv: float = 0.15,
  settle: int = 10, max_gap_s: int = 5) -> list[VoltageEvent]` — médianes sur `settle` périodes avant/après ;
  segments coupés aux trous (Review Focus 1). `dv < 0` = allumage (la tension baisse).
- `label_events(events, plug_transitions: list[tuple[datetime, str, float]],
  commands: list[tuple[datetime, str]]) -> list[tuple[VoltageEvent, str | None, float | None]]` —
  transition de prise à ±2 s (étiquette = device_id, puissance exacte = ΔP de la prise) ; commande IR
  à ±10 s suivie d'un palier ≥ 300 W estimés (étiquette = device_id de la clim, puissance inconnue).
- `calibrate_line(labeled: list[tuple[float, float, float]]) -> tuple[float, float, int] | None` —
  à partir de `(dv, dp_w, v)` des événements étiquetés par une prise : `R = |dv| / (dp_w / v)`,
  médiane et dispersion (écart absolu médian) des 50 derniers ; `None` s'il y en a moins de 3
  (Review Focus 3).
- `estimate_power(dv: float, v: float, r_ohm: float, dispersion: float) -> tuple[float, float]` —
  `(ΔP ≈ v × |dv| / r, incertitude relative = dispersion / r)`.
- Rejet des événements réseau (Review Focus 2) : un palier dont la remontée/baisse est suivie
  en moins de 1 s d'un palier inverse de même amplitude, ou dont `dh3` est incohérent avec le
  foyer, n'est pas un appareil ; le reste des événements non étiquetés passe par
  `steps.pair_steps` / `appliances.assign` existants avec `delta_w = ΔP estimé`.

- [ ] **Step 1:** Tests (données du simulateur, Task 2) : clim 1 100 W avec R = 0,5 → événement dv ≈ −2,41 V ;
  bruit 0,3 V sans charge → aucun événement ; trou de 10 min → aucun événement ; frigo sur prise étiquette
  l'événement et donne R = 0,5 ± 0,05 après 3 cycles ; puissance de la clim estimée à 1 100 W ± 15 % ;
  palier d'un voisin (sans transition de prise) non étiqueté ; moins de 3 événements étiquetés → `None`.
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(analysis): détecte les appareils par la tension et étalonne la ligne`.

---

### Task 6: Équilibrage sur le crédit et écart inexpliqué

**Files:** Create `server/src/wattou/analysis/hybride.py`, `server/tests/analysis/test_hybride.py`

**Interfaces:**
- `Part(cle: str, kwh: float, incertitude: float, mesuree: bool)`.
- `equilibrer(e_compteur: float | None, mesurees: dict[str, float], estimees: dict[str, tuple[float, float]])
  -> list[Part]` — si `e_compteur` est `None` (pas d'ancre récente, Review Focus 4) : parts estimées
  brutes, incertitude × 2, pas de part « reste » ; sinon `reste = e_compteur − Σ mesurées − Σ estimées` ;
  si `reste < 0`, les estimées sont réduites proportionnellement (Review Focus 5), `reste = 0` ;
  la part `"reste"` (« Fond et appareils non reconnus ») porte l'incertitude agrégée.
- `ecart_inexplique(parts: list[Part], e_compteur: float, fond_plausible_kwh: float, jours: float)
  -> Alert | None` — alerte `unexplained_load` si le reste dépasse `fond_plausible_kwh × jours × 1,5`
  et 25 % du décompte, sur un intervalle d'au moins 2 jours.

- [ ] **Step 1:** Tests : 10 kWh décomptés, 2 mesurés, 6 estimés → reste 2 ; 10 décomptés, 2 mesurés,
  12 estimés → estimées ramenées à 8, reste 0 ; pas d'ancre → incertitudes doublées, pas de reste ;
  reste à 40 % sur 3 jours → alerte ; sur 1 jour → pas d'alerte ; aucune part négative.
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(analysis): équilibre les estimations sur le crédit du compteur`.

---

### Task 7: Worker en mode hybride

**Files:** Modify `server/src/wattou/worker.py` ; Create `server/src/wattou/analysis/mode.py` ;
Test `server/tests/test_worker_hybride.py`

**Interfaces:**
- `mode_foyer(has_meter: bool, has_sonde: bool) -> Literal["compteur", "hybride", "aucun"]`.
- `analyze_foyer` : en mode `hybride`, lit les cycles de tension de la fenêtre, détecte, étiquette
  (transitions de `plug_readings` + `command_log`), met à jour `line_calibration`, estime, enregistre
  `voltage_events` et les activations ; à chaque nouveau relevé de crédit, équilibre l'intervalle et
  émet `unexplained_load` si besoin. Le mode `compteur` est strictement inchangé (les 105 tests existants passent).

- [ ] **Step 1:** Test d'intégration : 2 jours simulés `--sonde --sans-compteur` (frigo et fer sur prise,
  clim IR) → R étalonné à ±10 %, clim reconnue avec ≥ 80 % de ses allumages, part de la clim à ±20 %
  de la vérité après équilibrage sur deux relevés ; foyer en mode compteur : sortie identique à avant.
- [ ] **Step 2–4:** FAIL → implémenter → PASS (suite complète du serveur).
- [ ] **Step 5:** Commit `feat(server): analyse les foyers sans compteur mesuré`.

---

### Task 8: API — estimations, marges et résumé hybride

**Files:** Modify `server/src/wattou/api/schemas.py`, `server/src/wattou/api/routes_foyer.py` ;
Test `server/tests/api/test_api_hybride.py`

**Interfaces:**
- `Summary` : `mode: "compteur" | "hybride"`, `estimated_power: bool`, `calibration: "ok" | "en_cours"`.
  En mode hybride, `power_w` et `today_kwh` sont estimés (appareils en marche + fond moyen du dernier
  intervalle de crédit).
- `ApplianceOut` : `uncertainty: float | None` ; part `"reste"` libellée « Fond et appareils non reconnus ».

- [ ] **Step 1:** Tests : foyer hybride → `mode="hybride"`, `estimated_power=True`, parts avec incertitude ;
  pas encore d'étalonnage → `calibration="en_cours"` et pas d'erreur (Review Focus 3) ; foyer compteur
  → réponses identiques à avant (+ `mode="compteur"`).
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(api): expose les estimations hybrides et leurs marges`.

---

### Task 9: Application — affichage des estimations et étalonnage

**Files:** Modify `mobile/src/api/types.ts`, `mobile/src/ecrans/Accueil.tsx`, `mobile/src/ecrans/Appareils.tsx` ;
Create `mobile/src/ecrans/Etalonnage.tsx`, `mobile/app/etalonnage.tsx` ; Tests `mobile/test/hybride.test.tsx`

**Interfaces:**
- Accueil en mode hybride : « Aujourd'hui : ≈ 1 850 F », « En ce moment : ≈ 1 150 W » ;
  `calibration="en_cours"` → carte « Wattou apprend votre installation » avec bouton « Accélérer l'étalonnage ».
- Appareils : pastille « Estimation ± 12 % » quand `uncertainty` est présente.
- Écran d'étalonnage : « Allumez le fer à repasser branché sur la prise Wattou pendant 2 minutes,
  puis éteignez-le » avec compte à rebours ; le serveur reçoit les transitions comme d'habitude.

- [ ] **Step 1:** Tests : textes ≈ en mode hybride, absents en mode compteur ; pastille avec marge ;
  carte d'étalonnage quand `en_cours`.
- [ ] **Step 2–4:** FAIL → implémenter → PASS (`cd mobile && npx jest && npx tsc --noEmit`).
- [ ] **Step 5:** Commit `feat(mobile): affiche les estimations du mode sans compteur`.

---

### Task 10: Firmware de la sonde (PlatformIO)

**Files:** Create `firmware/sonde/platformio.ini`, `firmware/sonde/src/main.cpp`, `firmware/sonde/lib/dsp/dsp.h`,
`firmware/sonde/lib/dsp/dsp.cpp`, `firmware/sonde/test/test_dsp/test_dsp.cpp`, `firmware/sonde/include/config.example.h`,
`firmware/sonde/README.md` (schéma d'entrée ADC, liste de pièces)

**Interfaces:**
- `lib/dsp` (C++ pur, testable en natif) : `float rms(const float* x, size_t n)` ;
  `void cycle_rms(const float* x, size_t n, float fs, float f0, float* out, size_t* n_out)` ;
  `float frequency(const float* x, size_t n, float fs)` (passages à zéro interpolés) ;
  `void harmonics(const float* x, size_t n, float fs, float f0, float* h3, float* h5, float* h7, float* thd)`
  (Goertzel sur 3f0, 5f0, 7f0 et f0).
- `main.cpp` : I2S ADC 10 kHz, échelle `facteur_echelle` (NVS), buffers d'1 s, publication MQTT (TLS
  optionnel) du message `sonde` du contrat ; reconnexion Wi-Fi/MQTT ; horloge par NTP.
- `config.example.h` : Wi-Fi, hôte/port/identifiants MQTT, `FOYER_ID` (à copier en `config.h`, ignoré par git).

- [ ] **Step 1:** Tests natifs (`pio test -e native`) : sinus 230 V efficace → rms 230 ± 0,5 ;
  50 périodes produites pour 1 s ; fréquence 49,8 Hz retrouvée à ±0,02 ; sinus + 5 % de 3ᵉ harmonique →
  h3 = 0,05 ± 0,005 ; palier de −2 V à la période 20 visible dans `cycle_rms`.
- [ ] **Step 2–4:** FAIL → implémenter → PASS ; `pio run -e esp32` compile sans erreur.
- [ ] **Step 5:** Commit `feat(firmware): ajoute le firmware de la sonde de tension`.

---

### Task 11: Configurations ESPHome de l'expérience

**Files:** Create `firmware/esphome/prise-athom.yaml`, `firmware/esphome/clim-ir.yaml`,
`firmware/esphome/pince-reference.yaml`, `firmware/esphome/secrets.example.yaml`, `firmware/esphome/README.md`

**Interfaces:**
- Chaque appareil publie le contrat MQTT existant (`meta` retenu, `state`, `cmd`, `schedule`) sous
  `wattou/<foyer_id>/<device_id>/…` via le composant `mqtt` et des lambdas JSON.
- Prise : `plug` (puissance, marche/arrêt, programmations en mémoire). Clim : `ir_ac`
  (`climate_ir`, protocole en substitution — Midea/Coolix par défaut, à confirmer selon la marque).
  Pince de référence : `meter` (ATM90E26 + SCT-013), utilisée seulement pour l'expérience.

- [ ] **Step 1:** `esphome config <fichier>` valide pour les trois fichiers (avec `secrets.example.yaml`).
- [ ] **Step 2:** Comparer les messages générés (lambdas) au contrat : un test Python lit des exemples de
  payload extraits des lambdas et les valide avec les modèles pydantic.
- [ ] **Step 3:** Commit `feat(firmware): ajoute les configurations ESPHome de l'expérience`.

---

### Task 12: Outil d'analyse de l'expérience

**Files:** Create `analyses/experience/metriques.py`, `analyses/experience/rapport.py`,
`analyses/experience/tests/test_metriques.py`, `analyses/experience/README.md`

**Interfaces:**
- `rappel_precision(predits: list[datetime], verite: list[datetime], tolerance_s=5) -> (rappel, fausses_par_heure)`.
- `erreur_puissance(paires: list[tuple[float, float]]) -> float` (erreur relative médiane).
- `erreur_energie(parts: dict[str, float], verite: dict[str, float]) -> dict[str, float]`.
- `bruit_voisins(cycles, evenements_foyer) -> dict` (amplitude des variations non expliquées, jour/nuit).
- `rapport.py --foyer <id> --debut --fin --base <url>` : lit la base (référence = pince), calcule les
  critères de la spec, écrit `rapport-experience.md` avec un verdict par critère (atteint / non atteint).

- [ ] **Step 1:** Tests sur données du simulateur (vérité connue) : métriques exactes sur cas construits ;
  rapport généré avec les 4 critères.
- [ ] **Step 2–4:** FAIL → implémenter → PASS.
- [ ] **Step 5:** Commit `feat(analyses): calcule les critères de l'expérience hybride`.

---

### Task 13: Validation sur le simulateur et protocole de l'expérience

**Files:** Create `tests_e2e/test_hybride.py`, `docs/experience-hybride.md` ; Modify `Makefile` (`e2e-hybride`)

**Interfaces:**
- E2E : 7 jours simulés `--sonde --sans-compteur`, R = 0,5 Ω, voisins à 4 paliers/h, relevés de crédit
  matin et soir via l'API ; l'outil de la Task 12 produit le rapport ; les 4 critères de la spec doivent
  être atteints. Puis un balayage du bruit des voisins (2, 4, 8, 16 paliers/h) et de R (0,2 ; 0,5 ; 1 Ω)
  documente **où l'approche cesse de fonctionner** (tableau dans `docs/experience-hybride.md`).
- Protocole pour le fondateur : matériel et prix, montage de la sonde, emplacement des prises,
  pose temporaire de la pince de référence, calendrier (2 jours d'allumages contrôlés avec journal,
  12 jours de vie normale), relevés de crédit matin et soir, comment lancer le rapport.

- [ ] **Step 1:** Écrire le test e2e et le balayage ; `make e2e-hybride` → PASS au point nominal.
- [ ] **Step 2:** Rédiger le protocole avec le tableau du balayage.
- [ ] **Step 3:** Commit `test: valide l'approche hybride sur le simulateur et décrit l'expérience`.

---

## Hors de ce plan

- Capteur magnétique collé sur câble à deux fils (prototype séparé).
- Bruit électrique haute fréquence (signatures des alimentations électroniques).
- OCR de l'écran du clavier, lecture des SMS de recharge.
- TLS MQTT et droits par appareil en production (plan « sécurité phase 2 »).
