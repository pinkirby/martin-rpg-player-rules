# Création de personnage

> **Notation mathématique :** L'opérateur `//` désigne la **division entière** (arrondie vers l'entier inférieur, comme en programmation / floor(a / b)). Par exemple, 7 // 2 = 3.

Chaque joueur doit faire les **3 choix** suivants pour créer son personnage :

- **12 points** à distribuer dans les différentes caractéristiques
- **1 Archétype**
- **1 Talent**

---

## Description des statistiques

| Statistique | Description |
| :--- | :--- |
| **Points de vie** | Nombre de points de dégâts total qu'un ennemi doit infliger pour que le joueur tombe au combat. Chaque point de dégât encaissé réduit le total de points de vie de 1. À 0 point de vie ou moins, le joueur tombe au combat. |
| **Points d'action** | Nombre d'actions maximal qu'un joueur peut effectuer dans un même tour. |
| **Relances** | Nombre total de relances de dés avec lequel le joueur commence un combat. Utilisable à chaque jet de dé pour rejouer et changer sa valeur immédiatement (réduit le total de 1 ; impossible à 0). |
| **Points de mouvement** | Nombre total de déplacements qu'un joueur peut faire lors d'un tour. Un déplacement correspond à se déplacer sur une case adjacente sur la grille de jeu. |
| **Précision** | Dicte la difficulté à toucher une cible au combat. À 0, il est impossible de toucher une cible. Chaque point en précision augmente de 5% la chance de toucher la cible. |

### Statistiques de base

Valeur maximale de base pour chacune des statistiques du joueur :

| Statistique | Valeur |
| :--- | :---: |
| Points de vie | 30 |
| Points d'action | 3 |
| Relances | 1 |
| Points de mouvement | 3 |
| Précision | 7 |

---

## Possessions de départ

- **250 $**
- **1 Medkit**

---

## Inventaire

- 12 emplacements d'inventaire
- 4 places d'équipement
- 2 mains

---

## Caractéristiques

Les valeurs d'une caractéristique sont comprises entre **0 et 10**. Chaque point investi dans une caractéristique réduit la difficulté des tests d'habileté (voir la section *Tests d'habileté*).

| Caractéristique | Abréviation | Effets et bonus |
| :--- | :---: | :--- |
| **Force** | **STR** | +1 dégât par attaque au corps à corps par tranche de 3 points attribués (`STR // 3`). |
| **Perception** | **PER** | Augmente la précision du joueur de `PER // 2`. |
| **Endurance** | **END** | +1 maximum de points de vie par point attribué ; augmente les points de mouvement de `END // 3`. |
| **Charisme** | **CHR** | Réduit le coût d'achat des objets de 5% par point investi ; chaque marchand rencontré offre un bond de `(CHR // 4) * 10`$ à dépenser sur sa marchandise ; augmente la valeur de revente de chaque objet possédé: (`Prix de revente * (1 + CHR*(0.05))`). |
| **Intelligence** | **INT** | +1 dégât infligé par les explosifs par tranche de 3 points attribués (`INT // 3`). |
| **Agilité** | **AGI** | +1 dégât infligé par les armes à distance par tranche de 3 points attribués (`AGI // 3`). |
| **Chance** | **LCK** | Augmente le nombre maximal de relances du joueur de `LCK // 2`. |

---

## Archétypes

Un archétype offre l'option d'une action spéciale exclusive utilisable **une seule fois par tour** (sauf indication contraire).

### Bouncer
- **Passif :** Les dégats reçu par un allié adjacent peuvent être redirigés sur le Bouncer.
- **Action spéciale :**
  - Réduit de `(END // 4)` les dégâts infligés par les ennemis jusqu'au prochain tour du joueur.
  - **Déstabilise** les ennemis dans un rayon de `1 + (CHR // 4)` cases.
  - Force les ennemis (au choix) dans un rayon de `1 + (CHR // 4)`  d'engager le Bouncer si possible à leur prochain tour.

### Boxer
- **Passif :** Les poings inflige `2 + (STR // 3)` dégats.
- **Condition :** Avoir les deux mains vides.
- **Action spéciale :** Attaque une même cible avec une précision réduite de 2 jusqu'à ce qu'une des conditions suivantes soit vérifiée :
  - `2 + (STR // 2)` attaques ont été faites.
  - Une attaque subséquente est manquée (toute attaque faite après la toute première).

### Brawler
- **Passif :** Il gagne 1 de dégat supplémentaire par ennemi adjacent après le premier (`# Ennemi adj. - 1`).
- **Action spéciale :** Attaque 2 fois avec une arme au corps à corps équipée sans engager l'arme utilisée ainsi.

### Bully
- **Action spéciale :**
  - Rend `1 + (CHR // 6)` cibles immobiles dans un rayon de `1 + (CHR // 2)` cases jusqu'au prochain tour du Bully.
  - **Marque** les cibles `1 + (PER // 4)` fois.
  - Les alliés dans un rayon de `1 + (CHR // 3)` cases augmentent leur précision de `1 + (CHR // 4)` contre les cibles ennemies atteintes par cette action spéciale.
  - *Rappel :* Une cible ennemie ne peut être immobilisée qu'une seule fois par combat. Les immobilisations subséquentes sur une même cible la rendent **déstabilisée** à la place.

### Card Dealer
- N'a pas d'action spéciale. Au début de son tour, le joueur décide s'il souhaite lancer un **d10** (relances possibles). Selon le résultat, il obtient le bonus ou malus suivant pour le tour actif :

| d10 | Effet pour le tour actif |
| :---: | :--- |
| **1** | Réduit le total de points d'action disponibles de 1. |
| **2** | Réduit de `4 - (LCK // 4)` les points de dégâts infligés pour chacune des attaques. |
| **3** | Réduit de `4 - (LCK // 4)` la précision. |
| **4** | Augmente la précision du joueur de `2 + (LCK // 3)`. |
| **5** | Restaure `2 + (LCK // 3)` points de vie au joueur. |
| **6** | Augmente le maximum de points de mouvement de `2 + (LCK // 4)`. |
| **7** | Double les dégats infligés de la prochaine attaque au corps à corps et aux poings. |
| **8** | Double les dégats infligés de la prochaine attaque à distance. |
| **9** | Double les dégats infligés par le prochain explosif. |
| **10** | Augmente le total de points d'action disponibles de 1, obtient le talent d'un allié et double les dégats infligés de la prochaine attaque |

### Cowboy

- **Passif :** Lorsque le Cowboy équipe un pistolet, il peut attaquer avec immédiatement.
- **Condition :** Avoir une main vide et une main équipée d'une arme avec un barillet.
- **Action spéciale :** Attaque une même cible avec une précision réduite de 2 jusqu'à ce qu'une des conditions suivantes soit vérifiée :
  - `2 + (AGI // 2)` attaques ont été faites.
  - Une attaque subséquente est manquée (toute attaque faite après la toute première).
  - Le barillet est vide.

### Hitman
- **Passif :** À la fin de son tour, s'il n'a pas d'objectif en cours, un ennemi aléatoire devient son objectif. Lorsqu'il elimine son objectif, il dégage toutes ses armes équipées, gagne 1 action (il peut refaire son action spéciale si elle était utilisée) **(Maximum 1 fois par tour)**.
- **Action spéciale (au choix) :**
  - Recharge 2 armes équipées.
  - Attaque avec chacune des armes équipées.

### Leader
- **Passif :** Peut toujours dépenser une action pour donner une action à un allié adjacent.
- **Action spéciale :**
  - Cible `(CHR // 3)` alliés dans un rayon de `1 + (CHR // 2)` cases.
  - Désengage les armes équipées des alliés ciblés.
  - Redonne le maximum de points de mouvement du joueur.
  - Chaque joueur ciblé effectue son action (dans l'ordre établi par le Leader)

### Medic
- **Passif :** Obtient le double de medkit/bandage/vitamines lorsqu'il en aquiert. Utiliser un medkit/bandage/vitamines sur un allié adjacent ne coûte pas d'action. Peut restaurer au-delà du maximum de points de vie. Le surplus est divisé en deux (rounded down) et forme des points de vie temporaires supplémentaires et se retire à la fin du tour du joueur restauré.
- **Action spéciale (au choix) :**
  - Stabilise un allié et lui donne `1 + (INT // 2)` points de vie.
  - Charge un pistolet régénérateur d'un medkit/bandage/vitamines, tire sur une cible alliée (jet de précision requis pour toucher). Si touchée, la cible regagne les points de vie de l'objet chargé + `1 + (INT // 2)` points de vie.

### Professional Pitcher
- **Passif :** Lance les objets avec une portée accrue de `1 + (STR // 4)` cases. Peut toujours lancer n'importe quel type d'objet (sauf des munitions) pour infliger `2 + (STR // 3)` dégats à une cible. 
- **Action spéciale :**
  - Équipe jusqu'à un objet dans 2 mains libres.
  - Lance un objet équipé.

### Rogue
- **Passif :** Immédiatemment après son action spécial, il n'engage pas l'ennemi attaqué s'il se déplace pour sa prochaine action.
- **Condition :** Ne pas être engagé ou payer 1 action supplémentaire.
- **Action spéciale :**
  - Se déplace jusqu'à 2 cases vers un ennemi immédiatement (le déplacement doit se terminer adjacent à un ennemi).
  - Attaque un ennemi avec une arme de corps à corps à 1 main, le dégat de base de l'attaque est la somme des deux armes (c.-à-c) équipées. Les dégats infligés sont doublés.

### Rummager
- **Passif :** Hors combat, peut faire l'action de fouiller jusqu'à `1 + (LCK // 2)` fois entre chaque repos court au lieu d'une seule.
- **Condition :** Ne pas avoir l'aggro
- **Action spéciale (au choix) :**
  - Fait l'action de fouiller durant le combat
  - Fabrique et équipe une grenade improvisée dans une main libre : coûte `10 - (INT // 3)` balles et inflige autant de dégâts qu'une dynamite standard.

### Sniper
- **Passif :** Lorsqu'il obtient 1 sur un jet de précision, gagne 1 relance qu'il peut utiliser immédiatement.
- **Condition :** Ne pas être engagé par un ennemi.
- **Action spéciale :**
  - Attaque avec une arme à un coup (*Single shot*) avec un bonus de précision temporaire de `1 + (PER // 4)` pour l'attaque et double les dégats infligés de l'attaque.

### Soldier
- **Passif :** Hors combat, durant un repos, permet de greffer une arme de corps à corps (1 main) de l'inventaire ou un lance-grenade sur une arme à distance à 2 mains. Cette arme est ainsi **modifiée** (autant d'armes modifiées dans l'inventaire que souhaité ; une greffe peut remplacer l'existante). Un lance-grenade n'accepte qu'un seul type d'explosif (choisi à la fabrication). La greffe peut toujours être utilisé, par n'importe qui, pour une action. Une action de recharge peut recharger un lance-grenade.
- **Condition :** Avoir une arme modifiée équipée.
- **Action spéciale (1 choix, ne coûte pas d'action) :**
  - Attaque avec l'arme greffée et engage la greffe
  - Lance l'explosif chargé.
  - Charge le lance-grenade avec un explosif de l'inventaire.

### Spy
- **Passif :** Les cibles atteintes par une attaque silencieuse sont **marqué** `1 + (PER // 6)` fois.
- **Action spéciale :**
  - Provoque la perte de l'engagement des ennemis adjacents.
  - Donne une action de mouvement gratuite immédiatement (`3 + (END // 3)` cases max).
  - Provoque la perte de l'aggro pour le tour.
  - Rend la prochaine attaque silencieuse (ne provoque pas l'aggro des ennemis).

---

## Talents

| Talent | Effet |
| :--- | :--- |
| **Clumsy** | Lorsqu'un jet de dé fait rater la cible et que le résultat du dé est pair, obtient `1 + (LCK // 4)` relances (jusqu'au maximum de relances). |
| **Eagle Eye** | Les attaques à `6 - (PER // 3)` cases de distance ou plus ont `2 + (PER // 3)` de précision supplémentaire, rendent l'ennemi atteint **déstabilisé** et **marqué**. |
| **Informant** | Lorsqu'un allié devient adjacent au joueur durant le tour de ce dernier, l'allié gagne `1 + (CHR // 6)` points de mouvement supplémentaires au prochain tour et inflige `3 + (CHR // 3)` dégâts supplémentaires et `1 + (CHR // 3)` sur sa prochaine attaque. **Maximum 1 buff de l'Informant par joueur.** |
| **Light Foot** | Se déplacer ne provoque pas l'aggro des ennemis. Avoir toutes les mains vides donne `(END // 3)` points mouvements supplémentaires pour le tour (doit avoir les mains vide durant le déplacement) |
| **Loot Goblin** | Permet d'effectuer `1 + (LCK // 4)` pillages supplémentaires lors d'un repos. Obtient le double du butin à la fin du combat |
| **Long Arms** | Les armes corps à corps ont une portée accrue de 1 case. |
| **Lucky Bastard** | Augmente de `1 + (LCK // 6)` le nombre de faces du dé provoquant un coup critique (ex. : 7 en Chance = critiques sur 18, 19, 20). |
| **Maniac** | En attaquant avec une arme au corps à corps à 2 mains, peut attaquer jusqu'à `1 + (STR // 4)` cibles supplémentaires à portée. **Maximum 1 attaque dans le tour** |
| **Opportunist** | Lorsqu'un ennemi se désengage du joueur, celui-ci peut faire une action d'attaque avec une arme au corps à corps disponible (même si engagée) ou avec son poing s'il est disponible. |
| **Overconfident** | Permet de porter n'importe quelle arme dans une seule main. Si l'arme nécessite normalement 2 mains, sa précision est réduite de `3 - (PER // 3)`. |
| **Party Animal** | Peut consommer ou donner une boisson ou drogue gratuitement (sans utiliser d'action) **Maximum 1 fois par tour**. Les bonus des boissons et drogues consommées, offertes ou lancé à un allié sont doublés. Reçoit le double lorsqu'une boisson ou drogue est obtenue. |
| **Quick Pocket** | Obtient une main supplémentaire utilisable exclusivement pour lancer des objets ou équiper un explosif (pas d'arme). Permet d'effectuer gratuitement jusqu'à **1 action par tour** parmi : utiliser un consommable sur soi-même, utiliser un consommable sur un allié adjacent, ou donner un objet à un allié adjacent. |
| **Resilient** | Lorsque le joueur se fait infliger des dégats, il peut immédiatemment perdre l'aggro et ne plus être engagé par les ennemis adjacents |
| **Retaliator** | La première fois après son tour, lorsqu'il se fait attaquer par un ennemi engagé, il peut effectuer une contre-attaque avec une arme au corps à corps disponible (même si engagée) ou avec son poing s'il est disponible. |
| **Rocket Scientist** | Augmente le rayon d'impact des explosifs de `LCK // 3 - LCK // 9`. Le joueur et ses alliés sont immunisés aux explosifs durant le tour du joueur. Reçoit le double d'explosifs lorsqu'il en obtient. |
| **Rescuer** | Lorsqu'un allié a moins de la moitié de son maximum de points de vie, le joueur gagne `2 + (END // 3)` points de mouvement supplémentaires et `2 + (PER // 3)` de précision pour le tour. Les effets des medkits sont doublés. Le prochain medkit perdu n'est pas retiré de l'inventaire. |
| **Short Sighted** | Les armes à distance peuvent atteindre les cibles ennemies adjacentes. Lorsqu'il cible un ennemi adjacent avec une arme à distance à 2 mains, il peut attaquer immédiatement autre une cible à portée avec la même arme. **Maximum 1 fois par tour** |
| **Silent** | Lorsque le joueur n'a pas l'aggro, les attaques silencieuses n'engagent pas les armes utilisées. **Maximum 1 fois par tour** |
| **Sleight of Hands** | Peut déséquiper et équiper une arme pour 1 action au lieu de 2. Une fois par tour, peut faire 2 actions de recharge immédiatement au coût d'une action. Lorsqu'un chargeur ou barillet est vide, permet de faire une action de recharge gratuite immédiatement.|
| **Strategist** | S'il termine son tour avec au moins 1 point d'action disponible et n'avait pas déjà de point d'action supplémentaire de ce talent ce tour-ci, il gagne 2 points d'action supplémentaires au prochain tour. |
| **Versatile** | Lorsque 2 type d'armes différents (corps à corps, à distance, explosifs, main vide) sont équipés, peut au coût d'une action et une relance, attaquer avec une arme à 1 main de l'inventaire ou lancer un objet/explosif de l'inventaire. **Maximum 1 fois par tour** |

---

# Règles

## Lexique et règles additionnelles

- **Adjacence :** Deux entités ou cases sont considérées comme **adjacentes** si elles se touchent orthogonalement (haut, bas, gauche, droite).
- **À couvert :** Lorsqu'un joueur est à couvert d'un ennemi, cet ennemi perd 5 points de précision en attaquant ce joueur.
- **Engager une arme :** Consiste à *tap* (tourner/incliner) la carte correspondant à la main qui tient l'arme.
- **Engagement d'ennemi :** Être adjacent à un ennemi et attaquer, s'être fait attaquer ou terminer son mouvement adjacent à cet ennemi.
- **Équipement en main :** Une seule arme équipée par main.
- **Attaque de mêlée :** Toujours silencieuse.
- **Arme à distance :** Ne peut pas attaquer les ennemis adjacents (sauf exceptions explicitement prévues).
- **Déplacement et espace :** Deux joueurs ne peuvent pas occuper la même case.
- **État critique :** Lorsqu'un joueur perd tous ses points de vie, il tombe en état critique. Il doit lancer un dé 20 à chaque tour et obtenir un résultat supérieur à 15 pour se relever. En état critique, le joueur a 3 chances de se relever avant de perdre son personnage définitivement. Un allié stabilisé revient avec 1 point de vie.
- **Déstabilisé :** Réduit de 1 tout ce qui est mentionné sur la cible : **-1 dégât infligé**, **-1 point de mouvement** et **-1 en précision**.
- **Marqué :** un ennemi marqué se fait infligé 3 de dégats supplémentaires (par marque) la prochaine fois qu'il se fait infligé du dégat. Le cas échéant, il retire ses marques ensuite. Un dégat de marque ne peut pas être modifié ou doublé. Un ennemi peut avoir plusieurs marques à la fois.
- **Vente d'objets :** Valeur de revente de base = Coût de l'objet // 2.
- **Lecture des règles :** À tout moment, un joueur peut lire les règles du jeu, même au risque de « casser la vibe », sauf si son INT est strictement inférieur à 0 (ses capacités cognitives ne lui permettent pas de comprendre les règles).

---

## Hors combat

### Tests d'habileté (*Skill check*)

Le DM choisit la caractéristique testée et la difficulté. Le résultat minimal du dé est réduit de `Caractéristique // 4` (un test *Impossible* ne peut pas être réduit).

| Difficulté | Minimum requis de base | Formule avec caractéristique |
| :--- | :---: | :--- |
| **Facile** | 6 | `6 - (Caractéristique // 4)` |
| **Moyen** | 11 | `11 - (Caractéristique // 4)` |
| **Difficile** | 16 | `16 - (Caractéristique // 4)` |
| **Impossible** | 20 | 20 (non réductible) |

*Exemple :* Un test de Force (difficulté Moyenne) avec 6 en Force demande `11 - (6 // 4) = 11 - 1 = 10`.

### Repos

Durant un repos, un joueur peut :
- Remplir tous les chargeurs et barillets de ses armes.
- Équiper et déséquiper n'importe quelle combinaison d'armes autant de fois qu'il le souhaite.
- Effectuer une action de fouille (selon les conditions du type de repos).

| Type de repos | Conditions | Soins et échanges |
| :--- | :--- | :--- |
| **Repos court** | Autorisé par le DM ; uniquement après un combat ; **maximum 1 par combat** (entre deux combats). | Restaure le tiers (arrondi à l'entier supérieur) des points de vie. Peut faire 1 fouille. |
| **Repos long** | Uniquement dans certains endroits déterminés par le DM (ex. : motel). | Restaure tous les points de vie. Permet l'échange libre d'objets entre joueurs. |

### Fouiller

Lancer un **d10** pour ajouter des objets à l'inventaire :

| d10 | Objets obtenus |
| :---: | :--- |
| **1** | Rien |
| **2** | 1 Roche |
| **3** | 3 Balles standards |
| **4** | 6 Balles standards |
| **5** | 1 Consommable |
| **6** | 2 Munitions uniques |
| **7** | 1 Medkit |
| **8** | 1 Bâton de dynamite |
| **9** | 10 $ |
| **10** | 20 $ |

- **Consommables :** Bandage, Cola, Stimulant, Adrenaline.
- **Munitions uniques :** Cartouche de shotgun, Balle longue portée, Carreau, Flèche.

---

## En combat

### Ordre des tours

1. Il y a deux camps : **Alliés** et **Ennemis**.
2. Le DM et un joueur lancent chacun un dé. Le camp le plus élevé commence (en cas d'égalité, relancer).
3. Chaque camp choisit l'ordre des tours de ses membres (accord unanime des joueurs requis ; à la discrétion du DM pour les ennemis). Les joueurs agissent dans l'ordre établi, un à la suite de l'autre.

### Phase de début de tour

- Regagne le maximum de **points d'action**.
- Regagne le maximum de **points de mouvement**.
- **Désengage** ses armes engagées.

### Actions (1 point d'action par action)

#### 1. Attaquer
- Engage une arme équipée (en tournant la carte de la main correspondante) ou donne un coup de poing avec une main vide.
- Cible un ennemi à portée et effectue un **jet de précision** (1 jet par cible pour un explosif).
- Si réussi, inflige les dégâts calculés. Si une arme à munition est utilisée, retire 1 munition immédiatement.

##### Jet de précision (d20)
- **Succès :** Si la précision est supérieure à 0, un résultat compris entre `21 - Précision` et `20` (soit un nombre de faces égal à la valeur de précision). Si la précision est à 0, aucun succès n'est possible.
- **1 naturel :** Toujours un échec.
- **20 naturel :** Toujours un succès et un **coup critique**.
- **Armes à distance :** Ne peuvent pas atteindre les cibles adjacentes (sauf exception).
- **Arme de corps à corps :** Précision accrue de +2.

##### Portée (*Range*)

| Type / Arme | Portée |
| :--- | :--- |
| **Pistolet** | 5 cases |
| **Shotgun** | 3 cases |
| **Mêlée** | 1 case |
| **Rifle** | 9 cases |
| **Crossbow** | 6 cases |
| **Lancer** | 3 cases |

##### Coup critique et dégâts
- **Coup critique :** Double les dégâts infligés de l'attaque en cours.

| Type d'attaque | Formule de dégâts | Notes |
| :--- | :--- | :--- |
| **Corps à corps** | Dégâts de l'arme + `(STR // 3)` | Toujours silencieuse. |
| **Coup de poing** | 1 + `(STR // 3)` | Main vide. |
| **À distance** | Dégâts de l'arme + `(AGI // 3)` | Ne peut pas atteindre une cible adjacente. |
| **Explosifs** | Dégâts de l'explosif + `(INT // 3)` | Rayon d'explosion par défaut : 1 cases (+ la case de l'explosif) |

##### Aggro
Un joueur gagne le statut d'**aggro** si :
- Il attaque avec une arme (non silencieuse).
- Il attaque un ennemi adjacent.
- Un objet lancé attaque un ennemi.
- Il se déplace de **3 cases ou plus**.

Un ennemi est forcé d'attaquer uniquement les joueurs ayant l'aggro s'il y en a.

#### 2. Recharger
- Retire le chargeur d'une arme équipée et place un nouveau chargeur dans cette arme ; **ou**
- Remplit un chargeur de son inventaire de `2 + (LCK // 4)` balles (jusqu'à ce qu'il soit plein) et le place dans l'arme si aucun chargeur n'y est présent ; **ou**
- Remplit une arme équipée de `2 + (LCK // 4)` munitions (jusqu'à ce qu'elle soit pleine).

#### 3. Se déplacer
- Dépense jusqu'à son maximum de points de mouvement et se déplace d'autant de cases

#### 4. Équiper une arme ou un objet
- Prend un objet de son inventaire et le place dans une main vide disponible (désengage l'arme le cas échéant).

#### 5. Déséquiper une arme ou un objet
- Place un objet équipé d'une main vers l'inventaire.

#### 6. Consommer un objet
- Retire l'objet de l'inventaire et applique son effet sur soi ou sur un allié adjacent.

#### 7. Se désengager
- Lance un **d20** : se désengage des ennemis adjacents si le résultat est supérieur à `10 - (END // 3)`.
- *Engagement :* Un joueur ou ennemi qui attaque et est adjacent à une cible est **engagé** (pour un ennemi, cela requiert qu'il ait attaqué la cible au moins une fois en étant adjacent). Un joueur engagé par un ennemi ne peut plus bouger tant qu'il est engagé par cet ennemi.

#### 8. Stabiliser un allié
- Relève un allié tombé au combat et lui donne 1 point de vie.

#### 9. Donner un objet
- Donne un objet de l'inventaire ou équipé à un joueur adjacent (placé dans l'inventaire de la cible).

#### 10. Prendre un objet
- Prend un objet de l'inventaire ou équipé d'un allié adjacent (avec son consentement) et le place dans l'inventaire ou une main vide (désengagé).

#### 11. Lancer un objet
- Lance un objet équipé à une portée de 3 cases. Si c'est un consommable lancé sur un allié, celui-ci gagne directement ses effets.
- Un objet lancé qui n'a pas explosé ni été consommé est au sol.

#### 12. Ramasser un objet
- Rammasser un objet au sol sur la case du joueur.

#### 13. Perdre l'aggro
**Condition :** Ne pas être engagé
- Fait perdre le statut d'aggro au joueur.

#### 14. Action contextuelle
- Action créative à la discrétion du DM.

### Phase de fin de tour

- Perd les malus actifs du tour.
- Un joueur peut choisir de prendre l'aggro.
---

## Butin (*Loot*)

À la discrétion du DM à la fin d'un combat.
