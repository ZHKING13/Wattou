# Wattou — approche hybride sans accès au compteur

Date : 2026-11-30 · Statut : brouillon à valider · Complète `2026-11-23-wattou-poc-design.md`

## 1. Intention

Dans la majorité des foyers ivoiriens visés, **le compteur prépayé est dans une niche à l'extérieur**,
fermée pour éviter les vols : impossible d'y poser une pince. Le fil de phase n'est pas toujours
accessible seul à l'intérieur non plus (câble gainé à deux fils, tableau fermé).

L'approche hybride répartit la consommation par appareil **sans mesurer le courant total**, en
combinant trois sources qui compensent mutuellement leurs faiblesses :

| Source | Apporte | Faiblesse |
|---|---|---|
| **Mesure locale** — prises connectées, commandes infrarouges de la clim, pince seulement si un fil est accessible | « combien, exactement, pour certains appareils » | ne couvre pas tous les appareils |
| **Analyse réseau** — sonde branchée sur une prise qui mesure la tension (valeur efficace par période de 50 Hz, fréquence, harmoniques) | « quand, et quoi, pour les gros appareils » | puissance imprécise, bruit des voisins |
| **Relevés de crédit** — kWh affichés par le clavier du compteur prépayé (saisie, puis photo/OCR, puis SMS de recharge) | « combien au total, exactement, entre deux relevés » | ponctuel, pas de détail |

**Principe central :** les appareils mesurés (prises, infrarouge) servent de **professeurs** à
l'analyse réseau : chaque allumage d'un appareil connu étiquette l'événement de tension vu au même
instant et **étalonne la résistance de la ligne**, qui convertit une baisse de tension en watts. Le
crédit sert d'**ancre** : la somme des estimations est équilibrée sur ce que la CIE a décompté.

## 2. Objectifs, non-objectifs, anti-objectifs

### Objectifs
- Détecter les allumages / extinctions des appareils ≥ 500 W depuis une prise, sans toucher au compteur.
- Apprendre automatiquement les signatures des appareils sur prise et de la clim (commandes IR).
- Estimer la puissance des événements à partir de la baisse de tension, après étalonnage automatique.
- Répartir l'énergie décomptée par le compteur entre appareils, avec une **marge d'incertitude**.
- Garder un signal de fraude : consommation décomptée durablement inexplicable par les appareils.
- Valider tout cela par une **expérience de 2 semaines** chez le fondateur, contre une référence.

### Critères de réussite de l'expérience (contre la pince de référence)
- **Détection :** ≥ 80 % des allumages d'appareils ≥ 500 W détectés, ≤ 1 fausse détection par heure.
- **Puissance estimée** des événements étiquetés : erreur médiane ≤ 25 % après 24 h d'étalonnage.
- **Énergie par appareil** sur une semaine (clim, frigo, congélateur) : ≤ 20 % d'écart après
  équilibrage sur le crédit.
- **Bruit des voisins :** mesuré et documenté (amplitude des variations de tension non expliquées,
  jour/nuit), qu'il fasse réussir ou échouer le reste.

### Non-objectifs
- Reconnaître les petits appareils (< 200 W) par la tension seule.
- Bruit électrique haute fréquence (signatures des alimentations électroniques) : phase suivante,
  seulement si la détection par la tension seule ne suffit pas.
- OCR de l'écran du clavier et lecture des SMS : spécifiés plus tard ; la saisie manuelle du crédit
  suffit pour l'expérience.
- Produit commercial : ici on prouve la faisabilité.

### Anti-objectifs
- Présenter une estimation comme une mesure : toute valeur issue de l'analyse réseau porte
  « Estimation » et une marge.
- Accuser un branchement sauvage sur un signal faible : le signal de fraude hybride est un
  « écart inexpliqué à vérifier », jamais une accusation.
- Toute manipulation du 230 V par le ménage : la sonde est alimentée par un transformateur
  enfichable fermé.

## 3. Contraintes

- Réseau monophasé 230 V / 50 Hz ; tension instable (délestages, creux, surtensions).
- Plusieurs foyers sur le même transformateur BT : leurs appareils font aussi varier la tension.
- Résistance de la ligne compteur → maison inconnue a priori (longs branchements fréquents).
  Ordre de grandeur attendu : 0,2 à 1 Ω, soit 0,4 à 2 V de baisse pour 1 kW — à mesurer.
- Le crédit n'est relevé que quelques fois par semaine au début (saisie manuelle).
- Matériel bon marché, disponible à Abidjan ou sur AliExpress.

## 4. Approches considérées

| Approche | Verdict |
|---|---|
| Pince sur la sortie du compteur | Impossible : compteur dans une niche extérieure fermée |
| Pince ou bobine de Rogowski sur le fil de phase intérieur | Excellente **quand un fil est accessible** ; gardée comme mesure locale et comme référence de l'expérience |
| Capteur magnétique collé sur un câble à deux fils | Prometteur, à prototyper ; hors de cette conception |
| Tension seule (sonde sur prise) | Détecte les événements, mais puissance imprécise et pas de total |
| Application seule (inventaire + crédit) | Porte d'entrée sans matériel, mais estimation grossière |
| **Hybride : mesure locale + analyse réseau + crédit** | **Retenue** (décision du fondateur) |

## 5. Conception

### 5.1 La sonde réseau

- **Matériel :** ESP32 + transformateur 230 V → 9 V alternatif enfichable (le même que le kit),
  pont diviseur + point milieu à 1,65 V vers l'ADC, protection par diodes. Alternative de mesure :
  module ZMPT101B. Aucun fil 230 V accessible.
- **Logiciel embarqué (PlatformIO, ESP-IDF/Arduino, pas ESPHome** : le traitement à 10 kHz dépasse
  ce qu'ESPHome permet) :
  - échantillonnage ADC à **10 kHz** par I2S (200 points par période) ;
  - valeur efficace **par période** (50 valeurs par seconde), fréquence par passages à zéro ;
  - une fois par seconde, FFT sur 1 s : harmoniques 3, 5, 7 et taux de distorsion (THD) ;
  - étalonnage d'échelle stocké en mémoire (facteur réglé au premier branchement contre la tension
    affichée par une prise connectée).
- **Message MQTT** (une fois par seconde), nouveau `kind: "sonde"` du contrat :
  `wattou/{foyer}/sonde/state` →
  `{"ts", "v_cycles": [50 × V efficace], "freq", "thd", "h3", "h5", "h7"}` (environ 450 octets/s).

### 5.2 Mesure locale (existante)

- Prises connectées ESPHome : puissance exacte, transitions marche/arrêt.
- Émetteur IR de la clim : chaque commande envoyée (par l'app, une programmation ou la règle crédit
  bas) est **journalisée** avec son horodatage : un événement étiqueté « clim ».
- Pince : seulement si un fil est accessible ; pendant l'expérience, **une pince de référence**
  posée temporairement donne la vérité terrain.

### 5.3 Intelligence (serveur)

1. **Détection d'événements de tension :** paliers sur la suite des valeurs efficaces par période
   (médianes avant/après sur quelques périodes), robustes aux dérives lentes du réseau.
   On réutilise la logique de `analysis/steps.py` sur une autre grandeur.
2. **Étiquetage par les professeurs :** un événement de tension à ±2 s d'une transition de prise
   (ou à ±10 s d'une commande IR suivie d'un palier) reçoit l'étiquette de l'appareil.
3. **Étalonnage de la ligne :** pour chaque événement étiqueté par une prise,
   `R ≈ ΔV / ΔI` avec `ΔI = ΔP_prise / V`. Estimation glissante robuste (médiane des 50 derniers),
   avec sa dispersion.
4. **Puissance des autres événements :** `ΔP ≈ V × ΔV / R`, avec un intervalle issu de la
   dispersion de R. Les événements estimés passent ensuite par l'appariement et le regroupement
   existants (`steps.pair_steps`, `appliances.assign`), enrichis des écarts d'harmoniques comme
   caractéristiques secondaires.
5. **Équilibrage sur le crédit,** entre deux relevés :
   `E_compteur = E_prises + Σ E_estimées + E_reste`. Si `E_reste < 0`, les estimations sont
   réduites proportionnellement ; sinon `E_reste` est affiché comme « Fond et appareils non
   reconnus ». Chaque part porte une marge (propagée depuis R et la durée).
6. **Signal d'écart inexpliqué :** si `E_reste` dépasse durablement ce qu'un fond plausible explique
   (seuils à établir avec l'expérience), alerte « Une partie de la consommation décomptée n'est
   expliquée par aucun appareil » : piste de fraude, à vérifier.
7. **Puissance « en ce moment » et dépense du jour** : sans courant total, ce sont des
   **estimations** (appareils en marche + fond moyen calé sur le dernier intervalle de crédit),
   affichées avec « ≈ ».

### 5.4 Données

- `sonde_readings(foyer_id, ts, v_cycles real[], freq, thd, h3, h5, h7)` (hypertable si
  TimescaleDB présent).
- `voltage_events(foyer_id, ts, dv, dh3, dh5, dh7, label, source)`.
- `command_log(foyer_id, device_id, ts, payload)` — commandes envoyées aux appareils.
- `line_calibration(foyer_id, ts, r_ohm, dispersion, n)`.
- Un foyer est en **mode hybride** s'il a une sonde et pas de compteur mesuré ; le mode actuel reste
  inchangé sinon.

### 5.5 Simulateur

Le simulateur produit aussi des messages `sonde` : tension du réseau (dérive lente + événements
des voisins + bruit) moins `R × I_foyer`. Paramètres : R, amplitude des voisins. Cela permet de
développer et tester tout le serveur avant le matériel, et de savoir **à partir de quel niveau de
bruit des voisins** l'approche échoue.

### 5.6 Application

- Appareils : chaque part en mode hybride affiche « Estimation ± X % ».
- Accueil : « Aujourd'hui : ≈ 1 850 F » et « En ce moment : ≈ 1 150 W » en mode hybride.
- Écran d'étalonnage pour l'expérience : « Allumez le fer à repasser branché sur la prise Wattou
  pendant 2 minutes » (accélère le premier étalonnage).

## 6. L'expérience (2 semaines chez le fondateur)

| Élément | Rôle |
|---|---|
| Sonde réseau (ESP32 + transformateur 9 V AC) sur une prise | Source analyse réseau |
| Prise connectée sur le frigo (et une sur le fer) | Professeurs, énergie exacte |
| Émetteur IR sur la clim | Professeur clim |
| Pince de référence (SCT-013 + ATM90E26 + ESP32) sur un fil de phase accessible, même temporairement | Vérité terrain |
| Relevés de crédit (saisie dans l'app) matin et soir | Ancre |

Protocole : 2 jours d'allumages contrôlés (journal horaire), puis 12 jours de vie normale.
Analyse : rapport automatique (détection, puissance, énergie par appareil, bruit des voisins).

## 7. Décisions

**Décidé par le fondateur :** approche hybride (mesure locale + analyse réseau, + intelligence),
pas de connexion au compteur, faisabilité vérifiée par expérience.

**Choix proposés (à corriger) :** ajout du crédit comme troisième source ; prises/IR comme
professeurs ; sonde en PlatformIO (pas ESPHome) ; 10 kHz, harmoniques 3-5-7 ; bruit haute
fréquence repoussé ; critères chiffrés de l'expérience ; pince de référence temporaire.

## 8. Laissé au constructeur
- Seuils de détection, fenêtres, tolérances d'étiquetage.
- Circuit exact d'entrée ADC (valeurs de résistances, protection).
- Modèle d'incertitude (propagation simple suffit pour l'expérience).

## 9. Questions ouvertes
- Résistance réelle de la ligne chez le fondateur et niveau de bruit des voisins (c'est l'objet de
  l'expérience).
- Le clavier du compteur prépayé est-il à l'intérieur (lecture automatique possible plus tard) ?
- Un fil de phase est-il accessible au moins temporairement pour la pince de référence ?
- Marque et modèle de la clim (protocole IR).
