---
description: Génère un message de commit prêt à copier-coller pour le projet courant
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*)
---

Génère un message de commit pour les changements en cours dans le repo git du projet actuellement ouvert.

## Contexte à analyser

- Branche courante : !`git branch --show-current`
- État du working tree : !`git status --short`
- Changements indexés (staged) : !`git diff --cached --stat`
- Diff complet indexé : !`git diff --cached`
- Changements non indexés : !`git diff --stat`
- Diff complet non indexé : !`git diff`
- Style des commits récents : !`git log --oneline -15`

## Ta tâche

1. Analyse les changements ci-dessus. **Priorité aux changements indexés (staged)** s'il y en a ; sinon prends en compte l'ensemble des modifications du working tree.
2. Rédige **un seul** message de commit en suivant ces règles :
   - Sujet à l'impératif, ≤ 72 caractères, sans point final.
   - Respecte le style des commits récents (langue, présence ou non d'un préfixe de type `feat:`/`fix:`/etc.). Si les commits récents utilisent les Conventional Commits, fais de même ; sinon adopte leur convention.
   - Si les changements le justifient, ajoute un corps (séparé du sujet par une ligne vide) expliquant le *quoi* et le *pourquoi*, en bullet points si pertinent.
3. **N'exécute aucun commit.** Ne modifie rien. Ton seul livrable est le message.

## Format de sortie

Affiche uniquement le message dans un bloc de code, prêt à copier-coller, sans aucun commentaire avant ou après :

```
<sujet>

<corps optionnel>
```

Si $ARGUMENTS est fourni, prends-le en compte comme indication supplémentaire sur l'intention du commit.
