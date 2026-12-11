# Carte du déroulé — immo-matinale

**Pour la maintenance seulement : ne la lis pas pour travailler.** Le déroulé qui fait foi est
dans `SKILL.md`. Cette carte le résume, et le script de maintenance vérifie qu'elle porte
exactement les mêmes étapes. Si elles divergent, c'est la carte qu'on corrige.

```mermaid
flowchart TD
  A["« Prépare ma matinée »"] --> E1["1 · Voir ce qui est branché"]
  E1 -->|agenda ou boîte absents| Q["Brancher le connecteur, ou coller agenda et mails"]
  Q --> E2
  E1 --> E2["2 · Lire l'agenda : qui, où, quoi préparer, l'oubli probable"]
  E2 --> E3["3 · Trier les mails : ce matin, aujourd'hui, rien à faire"]
  E3 --> E4["4 · Préparer les relances : brouillons, jamais envoyés"]
  E4 --> E5["5 · Rendre la matinée : rendez-vous, mails, relances, to-do"]
  E5 -.->|si un mail le demande| OUT["immo-annonce, immo-reseaux-sociaux, immo-penser-savoir"]
```
