# Documents de conception

## Diagramme de flux d'utilisation

```mermaid
---
title: Flux d'utilisation App Mobile
---
flowchart TB
O((Ouverture))
P[Premier niveau non-résolu]
I[Indice]
R[Résolution niveau]
D{Dernier niveau ?}
M((Menu de fin))

O ==> P --> I
P ==> R 
I --> P
R ==> D 
D ==>|Oui| M
D -->|Non| P
```