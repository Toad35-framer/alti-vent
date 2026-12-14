# Alti-Vent — Rosace orographique selon NF EN 1991-1-4

Outil web d'analyse automatique du relief autour d'un site de construction pour la détermination du coefficient orographique **c₀(z)** selon la norme **NF EN 1991-1-4 §4.3.3 et son Annexe nationale française** (Eurocode 1 — actions du vent sur les structures).

> ⚠ **Avertissement** : Cet outil est fourni à des fins pédagogiques et d'assistance au pré-dimensionnement. Les résultats doivent être vérifiés par un professionnel qualifié.

---

## 🌬 Présentation

Pour calculer la pression dynamique de pointe du vent au sens de l'Eurocode 1, il faut vérifier si l'orographie du terrain (collines, falaises, escarpements) amplifie la vitesse du vent au-dessus du site. Cette vérification se fait **direction par direction** sur un rayon de 500 m à 1 km autour du site, en analysant la pente moyenne du terrain au vent.

**Alti-Vent** automatise toute cette analyse :

- Interrogation de l'API IGN Géoplateforme pour récupérer les altitudes du relief en haute résolution (1 m, RGE ALTI®)
- Tracé d'une **rosace** colorée de 12, 16 ou 24 directions selon la pente moyenne sur chaque azimut
- Lecture indicative du relief par direction (relief faible / procédure 1 / colline / falaise) : **le choix du cas vous revient**
- Calcul des paramètres géométriques **H, Lu, X** ou de l'altitude relative **ΔAc**
- **Calcul de c₀(z)** selon les procédures 1 et 2 de l'Annexe nationale, avec la hauteur z de votre choix
- Croisement avec les données **OpenStreetMap** (via Overpass API) pour estimer les catégories de terrain (0, II, IIIa, IIIb, IV) selon EC1
- Export d'une **page d'analyse** prête à insérer dans une note de calcul (SVG ou DOCX)
- **Vue 3D** du terrain avec fond de carte drapé et rosace suivant le relief
- **Recherche par adresse** et repositionnement du site d'un clic sur la carte

L'outil tourne **intégralement dans le navigateur** : pas de serveur, pas d'inscription, pas d'envoi de données. Il suffit d'un navigateur récent et d'une connexion internet (pour les appels API IGN et OSM).

---

## ✨ Fonctionnalités

### Carte et rosace
- Fond de carte **Photo aérienne IGN**, **Plan IGN**, **Analyse hauteur** (carte thermique d'altitude générée côté client), **Profil OSM** (catégories de terrain) ou **aucun fond**
- Rosace des pentes moyennes avec code couleur (vert < 5 % / orange 5 – 9 % / rouge ≥ 9 %)
- Bouton **"Corriger les altitudes < 0 m"** pour traiter les éventuelles valeurs aberrantes du MNT (zones côtières)

### Saisie du site
- Champs latitude / longitude séparés
- Champ **« coller GPS »** acceptant tous les formats cartes.gouv.fr, Google Maps, etc. (`48.5510, -2.7350`, `N48.5510 W2.7350`, `48,5510 ; -2,7350`...)
- Choix du rayon (500 m à 1 km), pas angulaire (15° à 45°), exemples préchargés

### Panneau Profil altimétrique
- Sélection manuelle du **cas** : Cas 1 — orographie variée (procédure 1), Cas 2 — colline ou falaise (procédure 2), avec arbre de décision et schémas originaux
- Affichage de **deux profils-diamètre** :
  - Diamètre principal (axe d'azimut sélectionné)
  - Diamètre secondaire (perpendiculaire)
- Cotes d'altitudes aux 5 points clés (−1000, −500, 0, +500, +1000 m)
- Surbrillance des 2 diamètres analysés sur la rosace
- **Toggle catégorie de terrain** (requiert pas angulaire = 15° pour la résolution EC1 ±15°)

### Analyse
- Pente moyenne sur chaque diamètre
- Procédure 1 : formule complète **Am = (2·Ac + AN1+AN2 + ... + AO2) / 10** avec les 8 valeurs cardinales détaillées
- Procédure 2 : paramètres **H, Lu, X signé** sur les 2 diamètres, pente au vent sur 10·H
- Fiche **c₀(z)** : étapes détaillées avec les numéros de formules de l'Annexe nationale (Tableau 4.7(NA) pour Smax, α, kred) ; H, Lu, X restent modifiables
- Pourcentages par catégorie EC1 (faisceau ±15°) basés sur les polygones OSM

### Exports
- **CSV** : synthèse par direction (1 ligne par azimut) + récap ΔAc global
- **SVG** : page d'analyse A4 portrait complète (rosace + 2 profils + paramètres + catégories)
- **DOCX** : version Word prête à insérer dans une note de calcul, avec le calcul de c₀(z)

---

## 🚀 Utilisation

### Option 1 — En ligne (recommandé)

L'outil est publié via GitHub Pages :

👉 **https://Toad35-framer.github.io/alti-vent/**

### Option 2 — En local

1. Téléchargez le fichier [`index.html`](./index.html) (ou clonez ce dépôt)
2. Ouvrez-le dans un navigateur récent (Chrome, Firefox, Edge, Safari)
3. Une connexion internet est nécessaire pour les requêtes vers l'API IGN et OSM

L'outil est entièrement contenu dans un seul fichier HTML : aucune installation, aucune dépendance à installer manuellement (Chart.js, JSZip et Three.js sont chargés via CDN à la volée).

---

## 🧭 Conformité normative

| Référence | Mise en œuvre |
|---|---|
| NF EN 1991-1-4 §4.3.3 + note de l'AN | Règle des 3° appliquée à la seule procédure 2, pente au vent sur 10·H ; plateau derrière une falaise concerné jusqu'à 8·H |
| Annexe nationale — procédure 1 | ΔAc sur 8 points à 500 m et 1000 m (4.12 et 4.13-NA) ; c₀(z) ; c₀ < 1 → 1, c₀ > 1,15 → étude spécifique |
| Annexe nationale — procédure 2 | Φ = H/Lu, L, Tableau 4.7(NA) (colline en chaîne, colline isolée, falaise), formule 4.15-NA |
| Annexe nationale, AN 2 | L'Annexe A de la NF EN 1991-1-4 n'est pas applicable en France : elle n'est pas utilisée |
| Catégories de terrain §4.3.2 | Faisceau ±15° autour de la direction du vent, classification 0 / II / IIIa / IIIb / IV |

**Limites connues** :
- La distinction colline en chaîne / colline isolée est laissée à l'utilisateur (largeur perpendiculaire au vent ≥ 10·H pour une chaîne)
- H, Lu et X sont lus sur le profil avec la précision du pas d'échantillonnage : à vérifier avant de retenir c₀
- Les catégories de terrain sont estimées à partir des tags OSM (`landuse`, `natural`, `building`, `place`, `leisure`) avec une priorité de classification mer > centre-ville > urbain > forêt/village > campagne. Une vérification manuelle reste recommandée pour les sites particuliers
- Le clamp littoral automatique préserve les dépressions terrestres réelles ; pour les zones où le MNT renvoie des bathymetries aberrantes (-1000 m parfois en bord de mer), utiliser le bouton "Corriger les altitudes < 0 m"

---

## 📂 Structure du dépôt

```
alti-vent/
├── index.html              ← l'outil complet, version en cours (autonome, ~375 KB)
├── alti-vent-v3.6.0.html   ← archive de la version 3.6.0
├── alti-vent-v3.3.0.html   ← archive de la version 3.3.0
├── alti-vent-v3.2.0.html   ← archive de la version 3.2.0
├── alti-vent-v3.1.0.html   ← archive de la version 3.1.0
├── alti-vent-v2.3.0.html   ← archive de la version 2.3.0
├── alti-vent-v1.0.0.html   ← archive de la version 1.0.0
├── CHANGELOG.md            ← historique des versions
├── LICENSE                 ← licence CC BY-NC-ND 4.0
└── README.md               ← ce fichier
```

---

## 🔧 Sources de données

- **IGN Géoplateforme — RGE ALTI®** : MNT haute résolution (1 m) sur la France métropolitaine, DROM et collectivités d'outre-mer
- **IGN Géoplateforme — WMTS** : photos aériennes (BD ORTHO) et fond Plan IGN
- **IGN Géoplateforme — Géocodage** : recherche par adresse et géocodage inverse

Les services IGN limitent le débit (5 requêtes par seconde pour l'altimétrie). En cas de doute sur un accès, le bouton **« Tester les accès IGN »**, en pied de page de l'outil, indique quel service ne répond pas.
- **OpenStreetMap** (tuiles + Overpass API) : occupation du sol pour les catégories de terrain
- **Norme NF EN 1991-1-4 et Annexe nationale** : formules et coefficients (les schémas de l'aide sont des dessins originaux, aucune figure de la norme n'est reproduite)

---

## 📜 Licence

[![Licence CC BY-NC-ND 4.0](https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr)

Cette œuvre est mise à disposition sous **licence Creative Commons
Attribution - Pas d'Utilisation Commerciale - Pas de Modification 4.0
International** ([CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr)).

Vous pouvez **partager** (copier et redistribuer) l'œuvre par tous moyens
et sous tous formats, à condition de :

- **Attribution (BY)** — créditer l'œuvre (Jean Pineau, Alti-Vent, NF EN 1991-1-4) et inclure un lien vers la licence
- **Pas d'utilisation commerciale (NC)** — usage non commercial uniquement
- **Pas de modification (ND)** — pas de distribution d'œuvre modifiée

Voir [LICENSE](./LICENSE) pour le texte complet.

> **Avertissement** — Cet outil est fourni à des fins pédagogiques et
> d'assistance au pré-dimensionnement. Les résultats doivent être
> vérifiés par un professionnel qualifié. L'auteur ne saurait être tenu
> responsable des conséquences d'une utilisation du logiciel pour un
> dimensionnement réel sans vérification indépendante.

---

## 👤 Auteurs

- **Jean Pineau** — Charpentier bois (Bretagne) — conception et spécifications
- **Claude** (Anthropic) — assistant de développement

---

## 🤝 Contribution

Les retours, suggestions et corrections sont bienvenus via les **Issues** GitHub ou en m'envoyant directement un message. Si vous identifiez un cas où l'outil donne un résultat erroné par rapport à un calcul manuel EC1, merci de joindre les coordonnées du site et la valeur attendue.
