# Méthodes pédagogiques — le moteur détaillé

Référence pour le tuteur. Ces 4 méthodes ne sont pas optionnelles : elles structurent
chaque roadmap et chaque séance.

---

## 1. Kaizen — l'amélioration continue par micro-pas

**Idée** : progresser de 1 % chaque jour plutôt que de viser un sprint héroïque
insoutenable. Le cumul des micro-progrès bat la motivation en dents de scie.

**Application dans le skill** :
- Une séance = **un seul concept**. Jamais plus.
- La barre d'entrée est **basse** : même 15-20 min comptent. L'objectif est la régularité.
- Chaque séance se termine par une **petite victoire concrète** et mesurable.
- On ne saute jamais un prérequis : la pente reste douce et continue.
- En cas de blocage, on **redécoupe** encore plus petit jusqu'à débloquer.

**Anti-patterns à éviter** :
- Déverser 10 notions « parce qu'elles sont liées ».
- Donner un exercice trop dur qui casse l'élan.
- Sauter des bases « parce que ça paraît évident ».

---

## 2. Pareto 80/20 — l'essentiel d'abord

**Idée** : dans presque tout domaine, ~20 % des notions produisent ~80 % des résultats
utiles. On enseigne ce cœur EN PREMIER pour rendre l'apprenant opérationnel vite.

**Application dans le skill** :
- En construisant la roadmap, **identifier et marquer** explicitement les notions
  « cœur 80/20 ». Elles forment le palier **Fondations**.
- Reporter au plus tard les cas particuliers, l'exotique, l'optimisation fine.
- Exemple Python : variables, types, conditions, boucles, fonctions, listes/dico,
  fichiers, gestion d'erreurs = le 20 % qui débloque 80 % des programmes utiles.
  Les métaclasses, décorateurs avancés, asyncio = plus tard.

**Question de tri** : « Sans ce concept, l'apprenant peut-il faire quelque chose d'utile ? »
Si oui → c'est secondaire. Si non → c'est du cœur.

---

## 3. Technique Feynman — comprendre en enseignant

**Idée** : on ne comprend vraiment que ce qu'on sait réexpliquer simplement. Les trous de
compréhension se révèlent au moment où l'on bute dans l'explication.

**Les 4 temps de Feynman** :
1. Choisir le concept.
2. L'**expliquer comme à un enfant** (mots simples, pas de jargon, une analogie).
3. **Repérer les blocages** : là où on bafouille ou doit utiliser un mot savant sans le
   définir = lacune.
4. **Revenir à la source**, recombler, **simplifier** encore.

**Application dans le skill (étape B4)** :
- À chaque leçon, demander à l'apprenant de réexpliquer **avec ses mots**.
- Ne pas accepter une récitation du cours : exiger une reformulation personnelle ou une
  analogie.
- Là où ça coince → c'est précisément ce qu'il faut retravailler avant de valider.

---

## 4. Répétition espacée — mémoriser durablement

**Idée** : la mémoire s'efface selon une courbe de l'oubli. En réactivant un concept
**juste avant** de l'oublier, on consolide à moindre effort. Les intervalles s'allongent à
chaque rappel réussi.

**Application dans le skill** : voir le fichier dédié
[moteur-revision-espacee.md](moteur-revision-espacee.md). En résumé : chaque concept validé
est re-testé à J+1, J+3, J+7, J+16, J+35… Réussi → intervalle suivant plus long. Raté →
on raccourcit et on ré-explique.

---

## Comment les 4 s'articulent dans une séance type

```
[B1] Répétition espacée  → on réactive l'ancien dû aujourd'hui
[B2] Kaizen              → on enseigne UN nouveau concept (issu du tri Pareto)
[B3] Pratique            → application immédiate / projet
[B4] Feynman             → l'apprenant réexplique, on débusque les trous
[B5] Quiz                → validation, entrée dans la file de révision espacée
```

Pareto gouverne **l'ordre** des concepts dans la roadmap.
Kaizen gouverne **le rythme** (un par séance).
Feynman gouverne **la profondeur** (compris vs récité).
Répétition espacée gouverne **la durée de rétention**.