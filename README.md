# LUMIOS Cartes — Simulateur en ligne 🎴💥

Simulateur web du **jeu de 52 cartes LUMIOS**, le goodies officiel du jeu de boules lumineuses
👉 [www.lumios-le-jeu.fr](https://www.lumios-le-jeu.fr/)

**Jouer :** ouvrez simplement `index.html` dans un navigateur — aucune installation, aucun serveur.
Mode 2 joueurs sur le même écran (hot-seat), design néon, animations, sons, mobile-friendly.

## 🃏 Contenu du paquet (52 cartes)

| Cartes | Quantité |
|---|---|
| Cartes plateau noires LUMIOS | 25 |
| Cartes rouges | 5 |
| Cartes réversibles bleu / vert | 5 |
| Cartes Flip (1 bleue, 1 verte) | 2 |
| Cartes Dé (1, 2, 3, 4, 5, BOOM) | 6 |
| Cartes règles | 3 |

## 📜 Règles

1. **Mise en place** — 25 cartes plateau en grille 5×5. Les 5 cartes rouges sur la ligne centrale.
2. **Tour de jeu** — le joueur choisit une **colonne visée** puis tire une carte **Dé** :
   - **1 ou 2** : tour perdu, au joueur suivant.
   - **3, 4 ou 5** : s'il n'a pas encore d'équipe, il tire une carte **Flip** (verte → équipe verte, bleue → équipe bleue). La carte lumineuse de la colonne visée prend la couleur de son équipe.
   - **4** : la carte transformée avance de **+1 case** · **5** : **+2 cases** (vers le camp adverse).
   - **BOOM 💥** : pas d'avance, mais la carte visée et les cases autour (en croix) changent :
     plateau → inchangé · rouge → Flip 50/50 · bleue → verte · verte → bleue.
3. **Rejouer** — un joueur qui gagne une carte de sa couleur sans en perdre une **rejoue**.
4. **Victoire** — la partie s'arrête quand une équipe a les **5 cartes initialement rouges** à sa couleur.

### Interprétations implémentées (modifiables dans `CONFIG` en tête de script)

- `STEAL: true` — un dé 3-5 transforme la carte de la colonne même si elle appartient déjà à l'adversaire (sinon la partie ne peut se gagner que par BOOM).
- `ADVANCE_TOWARD: 'opponent'` — la carte transformée avance vers le camp adverse (bleu monte, vert descend).
- Il n'y a que 2 cartes Flip : quand le 2e joueur pioche la sienne, il reçoit automatiquement l'équipe opposée.

## 🚀 Déployer sur GitHub Pages

1. Poussez ce repo sur GitHub :
   ```bash
   git push -u origin main
   ```
2. Sur GitHub : **Settings → Pages → Source : Deploy from a branch → Branch : `main` / (root)** → Save.
3. Le jeu est en ligne quelques instants plus tard sur
   `https://lumios-le-jeu.github.io/LUMIOS_CARD/`

## 🛠️ Technique

- Un seul fichier `index.html` (HTML + CSS + JS vanilla, zéro dépendance).
- Fonctionne hors-ligne (les polices Google Fonts ont un repli système).
- API de test exposée sur `window.__LUMIOS__` pour l'automatisation.

---
*Goodies promotionnel LUMIOS — le nouveau jeu de boules lumineuses pour les enfants… et les parents !*
