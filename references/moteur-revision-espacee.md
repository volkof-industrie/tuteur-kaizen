# Moteur de répétition espacée

Algorithme simple (inspiré de Leitner / SM-2 simplifié) pour planifier les révisions.
Le tuteur l'applique à l'étape **B1** de chaque séance et met à jour `revisions.md`.

## Principe

Chaque concept validé possède un **niveau** (0, 1, 2, 3…). Le niveau détermine l'intervalle
avant la prochaine révision :

| Niveau | Intervalle avant prochaine révision |
|--------|-------------------------------------|
| 0 (juste validé) | J+1 |
| 1 | J+3 |
| 2 | J+7 |
| 3 | J+16 |
| 4 | J+35 |
| 5+ | J+90 (acquis solide, entretien rare) |

## Règle de mise à jour

À chaque révision d'un concept :
- **Réussi facilement** → niveau +1 (intervalle s'allonge).
- **Réussi avec hésitation** → on garde le même niveau (on re-teste au même intervalle).
- **Raté** → niveau remis à 0 (révision dès J+1), et **re-explication** courte du concept
  pendant la séance.

## Format dans `revisions.md`

Tableau Markdown trié par date de prochaine révision (la plus urgente en haut) :

```markdown
| Concept | Niveau | Dernière révision | Prochaine révision | Notes |
|---------|--------|-------------------|--------------------|-------|
| Boucles for | 2 | 2026-05-20 | 2026-05-27 | OK, hésite sur range() |
| Fonctions | 0 | 2026-05-30 | 2026-05-31 | raté hier, à reprendre |
```

## En début de séance (B1)

1. Lire `revisions.md`.
2. Sélectionner les concepts dont `Prochaine révision` ≤ aujourd'hui.
3. Si plusieurs sont dûs, en réviser **3 à 5 max** (Kaizen : ne pas surcharger). Prioriser
   les plus en retard et les niveaux bas.
4. Pour chacun : 1 question rapide → ajuster le niveau → recalculer la prochaine date.
5. Réécrire le tableau trié.

## Cas du mode examen

À l'approche de la date d'examen, **densifier** les révisions : raccourcir les intervalles
des concepts encore fragiles et programmer des **simulations d'épreuve** complètes dans les
derniers jours du rétro-planning.