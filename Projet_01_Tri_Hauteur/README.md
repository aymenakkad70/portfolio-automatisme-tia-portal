# Projet 1 : Ligne de tri automatisé par hauteur

**Logique combinatoire, sécurité pupitre et comptage | Siemens S7-1200 | TIA Portal V20 | LADDER | S7-PLCSIM**

Auteur : **Aymen AKKAD** ([LinkedIn](https://www.linkedin.com/in/aymen-akkad) · [GitHub](https://github.com/aymenakkad70))

![Démonstration](media/demo_projet_01.gif)

> Vidéo complète (2 min 20) : [media/demo_projet_01.mp4](media/demo_projet_01.mp4). Elle présente le cahier des charges, l'architecture du programme et un enregistrement vidéo réel de TIA Portal et S7-PLCSIM en fonctionnement : tri des pièces hautes et basses, comptage, test d'arrêt d'urgence puis réarmement.

---

## Cahier des charges

**Objectif** : trier automatiquement deux familles de pièces selon leur hauteur et compter chaque famille.

| N° | Exigence | Moyen de validation |
|---|---|---|
| E1 | Une pièce haute (B1 et B2 actifs) part sur le convoyeur **gauche** (vérin Q100.2) | Table de visualisation + table SIM |
| E2 | Une pièce basse (B1 seul actif) part sur le convoyeur **droit** (vérin Q100.3) | Table de visualisation + table SIM |
| E3 | Chaque pièce triée est comptée (compteurs CTU hautes / basses) | Valeurs du DB en ligne |
| E4 | Le convoyeur d'entrée s'arrête tant qu'une pièce occupe le transfert | Q100.0 à 0 pendant le tri |
| S1 | Arrêt d'urgence NF (I101.3) : coupure de tous les actionneurs, défaut mémorisé, voyant rouge Q100.7 | Test AU en plein cycle |
| S2 | Réarmement autorisé seulement AU relâché (voyant jaune Q101.0) ; il efface le défaut et remet les compteurs à zéro | Test AU |
| S3 | Aucun redémarrage automatique : Réarmement puis Marche obligatoires | Test AU |
| S4 | Arrêt normal par bouton NF (I101.1) | Table SIM |

**Déroulement d'un cycle** : Marche, mesure de hauteur devant B1/B2 (résultat mémorisé), arrivée sur le transfert, aiguillage gauche ou droite, détection en sortie du transfert, comptage, cycle suivant.

Toutes les exigences ont été validées en simulation (voir la vidéo).

## 1. Contexte industriel

Une ligne de convoyage reçoit des cartons de deux hauteurs. Deux capteurs photoélectriques, placés à deux hauteurs différentes, identifient chaque pièce. Un transfert à chaînes l'aiguille ensuite :

- **pièce haute** vers le convoyeur d'évacuation **gauche** ;
- **pièce basse** vers le convoyeur d'évacuation **droit**.

Chaque catégorie est comptée. Le pupitre opérateur gère la Marche, l'Arrêt, le Réarmement des défauts et l'**Arrêt d'urgence** avec coupure de toutes les sorties.

Le cahier des charges est inspiré de la scène *Sorting by Height (Basic)* de Factory I/O : convoyeur d'entrée, capteurs bas et haut, transfert à chaînes, convoyeurs gauche et droit.

## 2. Mise en service virtuelle (méthode)

Le programme a été validé **sans matériel**, uniquement avec S7-PLCSIM V20 :

| Élément | Rôle |
|---|---|
| `OB1` + `FC_Securite_Pupitre` + `FB_Tri_Hauteur` | Programme de l'installation (ce qui irait dans une vraie CPU) |
| `OB30` `OB_Jumeau_Numerique` (interruption cyclique 100 ms) | Appelle le jumeau numérique, jamais OB1 |
| `FB_Jumeau_Tri_Hauteur` (SCL) | Simule les pièces (motif haute, basse, basse, haute), les convoyeurs et le transfert, et écrit les capteurs `%I100.x` à partir des sorties API |
| Table SIM PLCSIM | Pupitre opérateur : AU, Arrêt, Marche, Réarmement |

Les capteurs simulés sont placés dans des octets d'entrée libres (`%IB100`, `%IB101`). Aucun module physique ne vient donc écraser les valeurs simulées. Sur une installation réelle, il suffirait de ne pas charger `OB30` / `FB_Jumeau_Tri_Hauteur` et de réadresser les E/S sur les voies de la CPU.

**Résultat mesuré en simulation :** les compteurs CTU évoluent en parallèle (par exemple 29 pièces hautes et 28 pièces basses après plusieurs minutes), ce qui est cohérent avec le motif généré par le jumeau.

## 3. Tableau des entrées / sorties

| Mnémonique | Adresse | Type | Description |
|---|---|---|---|
| `Capteur_Presence_Entree` | %I100.0 | Bool | Pièce présente en entrée du convoyeur |
| `Capteur_Hauteur_Basse` | %I100.1 | Bool | Capteur bas : détecte toute pièce |
| `Capteur_Hauteur_Haute` | %I100.2 | Bool | Capteur haut : détecte uniquement les pièces hautes |
| `Capteur_Piece_Transfert` | %I100.3 | Bool | Pièce arrivée sur le transfert à chaînes |
| `Capteur_Entree_Gauche` | %I100.4 | Bool | Pièce entrée sur l'évacuation gauche (hautes) |
| `Capteur_Sortie_Gauche` | %I100.5 | Bool | Fin du convoyeur gauche |
| `Capteur_Entree_Droite` | %I100.6 | Bool | Pièce entrée sur l'évacuation droite (basses) |
| `Capteur_Sortie_Droite` | %I100.7 | Bool | Fin du convoyeur droit |
| `BP_Marche` | %I101.0 | Bool | Bouton Marche (NO) |
| `BP_Arret` | %I101.1 | Bool | Bouton Arrêt (NF, 1 = non actionné) |
| `BP_Rearmement` | %I101.2 | Bool | Réarmement défauts (NO), remet aussi les compteurs à zéro |
| `AU_Arret_Urgence` | %I101.3 | Bool | Arrêt d'urgence (NF, 0 = AU actionné) |
| `Moteur_Convoyeur_Entree` | %Q100.0 | Bool | Moteur du convoyeur d'alimentation |
| `Transfert_Avance` | %Q100.1 | Bool | Rouleaux du transfert à chaînes |
| `Verin_Tri_Gauche` | %Q100.2 | Bool | Aiguillage vers la gauche (pièces hautes) |
| `Verin_Tri_Droite` | %Q100.3 | Bool | Aiguillage vers la droite (pièces basses) |
| `Moteur_Convoyeur_Gauche` | %Q100.4 | Bool | Moteur évacuation gauche |
| `Moteur_Convoyeur_Droite` | %Q100.5 | Bool | Moteur évacuation droite |
| `Voyant_Marche` | %Q100.6 | Bool | Voyant vert : installation en marche |
| `Voyant_Defaut` | %Q100.7 | Bool | Voyant rouge : défaut arrêt d'urgence |
| `Voyant_Rearmement` | %Q101.0 | Bool | Voyant jaune : AU relâché, réarmement attendu |
| `Systeme_En_Marche` | %M10.0 | Bool | Cycle autorisé |
| `Defaut_AU` | %M10.1 | Bool | Défaut AU mémorisé |

La table complète est importable dans TIA Portal : [`sources/Table_Variables_Tri_Hauteur.xlsx`](sources/Table_Variables_Tri_Hauteur.xlsx).

## 4. Architecture du programme

```
OB1  Main (cycle)                  aucun code métier
 ├── FC1  FC_Securite_Pupitre       LADDER, 5 réseaux
 └── FB1  FB_Tri_Hauteur  + DB1     LADDER, 11 réseaux
          ├── CTU_Pieces_Hautes     multi-instance
          └── CTU_Pieces_Basses     multi-instance
OB30 OB_Jumeau_Numerique (100 ms)  SCL, simulation uniquement
 └── FB2 FB_Jumeau_Tri_Hauteur + DB2
```

**FC_Securite_Pupitre (LADDER)**
1. Défaut AU mémorisé par auto-maintien, acquitté par le Réarmement une fois l'AU relâché.
2. Marche / Arrêt avec auto-maintien, interdit tant qu'un défaut est présent (coupure de toutes les sorties métier).
3. à 5. Voyants Marche, Défaut et Réarmement attendu.

**FB_Tri_Hauteur (LADDER)**
1. `Fin_Tri` : pièce arrivée sur un convoyeur d'évacuation.
2. `Tri_En_Cours` : pièce sur le transfert, auto-maintien jusqu'à la fin du tri.
3. `Piece_Haute` : hauteur mémorisée au passage du capteur haut, effacée en fin de tri.
4. et 5. Convoyeur d'entrée et rouleaux du transfert, arrêtés pendant l'aiguillage.
6. et 7. Aiguillage gauche (pièce haute) ou droite (pièce basse).
8. et 9. Convoyeurs d'évacuation.
10. et 11. Comptage par catégorie (CTU).

Compilation : **0 erreur**. Les 3 avertissements sont liés à la simulation : utilisateur « Anonymous » en accès complet pour la simulation, E/S `%I100.x` hors modules physiques, pas de niveau de protection. Sur une vraie machine, ces réglages de sécurité seraient bien sûr resserrés.

## 5. Galerie

| | |
|---|---|
| ![Configuration matérielle](media/01_config_materielle.png) **01. Configuration matérielle** : CPU 1214C DC/DC/DC, interface PROFINET 192.168.100.1 | ![Table des variables](media/02_table_variables.png) **02. Table des variables** commentée |
| ![Code Ladder](media/03_code_ladder.png) **03. Code Ladder** : OB1 (appels) et réseaux du FB | ![Visualisation en ligne](media/04_monitoring_online.png) **04. Visualisation en ligne** : table de visualisation, DB d'instance et Ladder |
| ![Simulation PLCSIM](media/05_simulation_plcsim.png) **05. Simulation PLCSIM** : table SIM du pupitre et des actionneurs | |

> Note : la scène 3D Factory I/O prévue à l'origine n'a pas pu être utilisée (pas de licence active sur le poste). La validation s'appuie donc sur PLCSIM et un jumeau numérique écrit en SCL.

## 6. Fichiers

- `Projet_01_Tri_Hauteur.ap20` et dossiers associés : projet TIA Portal V20
- `sources/FB_Jumeau_Tri_Hauteur.scl` : source du jumeau numérique
- `sources/Table_Variables_Tri_Hauteur.xlsx` : table des variables importable
- `media/` : captures et vidéo
