# Options

## The teacher's computer

On the left of her desk. Look at it and **right-click**: the game options, written in chalk like her board, in three tabs (Game, Grades, Conduct). Right click raises or switches on, left click lowers or switches off; hover an option to see what it does. Only the **world's host** (singleplayer, LAN) or an **operator** can open it: Miss Boulon tells anyone else off. In the classroom workshop (`/run classe editer`) the computer is a marker like the bell or the door: move it, then `/run classe sauver`. Changing a grade value regrades every run at once.

| Column | Option | What it does |
|---|---|---|
| Game | Mode | **Ultra** (default): no natural regeneration during the run. **Hardcore**: health comes back on its own. |
| | Linked hunger | In hardcore: nobody regenerates while a teammate's hunger bar is not full (their heads show above the hunger bar). |
| | Punishments | The crypt and its forfeits for whoever makes the class lose too often (on by default). |
| | No crypt for | Nobody goes to the crypt during the first runs (3). |
| | Chatter | How much Miss Boulon talks: quiet, normal, chatty. |
| | Theme | Pink or building site colours. |
| Grades | Starting grade | 14. |
| | Step validated | +1 each. |
| | Bon point | +1 each (other than a step's). |
| | Mauvais point | -1 each. |
| | Heart lost | -1 each. |
| | Heart given back | +1 each (golden apple, potion…). |
| | Defeat | -5 for losing the run. |
| | Graded runs | How many last runs the grade averages (5). The tab writes the whole formula out. |
| Conduct | 8 rules | Off by default. Heal (+1 per 2 hearts given back), feed (+1), save (+2), first chest (+1), hit a classmate (-3), fall (-2), fire, lava or drowning (-1), hunger damage (-1). |

Below: **Edit the classroom** (the classroom workshop; `/run classe sauver` saves it), **Wiki**, **Credits**.

## config.json

Everything is also in `<world>/sharedhearts/config.json`: `recompenses` (grades, mode, conduct rules, class rewards) and `donjon` (punishments).

## Français

**L'ordinateur de la maîtresse**, à gauche de son bureau : on le vise, **clic droit**, et les options de la partie s'écrivent à la craie comme sur son tableau, en trois onglets (Partie, Notes, Conduite). Clic droit pour augmenter ou activer, clic gauche pour diminuer ou couper ; le survol explique chaque option. Seuls **l'hôte du monde** ou un **op** peuvent l'ouvrir : Maîtresse Boulon remet les autres à leur place. Dans l'atelier de la classe (`/run classe editer`), l'ordinateur est un repère comme la cloche ou la porte : on le déplace, puis `/run classe sauver`. Changer une valeur de note recalcule toutes les runs aussitôt.

- **Partie** : Mode (**Ultra** par défaut, aucune régénération naturelle ; **Hardcore**, la vie remonte toute seule), Faim liée (en hardcore, personne ne régénère tant qu'un coéquipier a faim), Punitions (la crypte, actives par défaut), Sans crypte (les 3 premières runs), Bavardage de Maîtresse Boulon, Thème (rose ou chantier).
- **Notes** : Note de départ (14), Étape validée (+1), Bon point (+1), Mauvais point (-1), Cœur perdu (-1), Cœur rendu (+1), Défaite (-5), Runs notées (5). L'onglet écrit la formule complète.
- **Conduite** : les 8 règles, coupées par défaut (soigner, nourrir, sauver, premier coffre, taper un camarade, chute, feu ou lave ou noyade, faim).

En bas : **Éditer la classe**, **Wiki**, **Crédits**. Tout est aussi dans `<monde>/sharedhearts/config.json`.
