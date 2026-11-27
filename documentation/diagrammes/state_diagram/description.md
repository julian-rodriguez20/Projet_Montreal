Le diagramme d'états UML (`us8_state_diagram.png`) modélise le cycle de vie d'une demande d'adhésion à une sortie (cas d'utilisation **UC-08**) :
- **En attente :** État initial atteint lorsqu'un utilisateur soumet une demande (`UC-07`), à condition que la sortie soit ouverte, qu'il reste une place libre et qu'il n'y ait pas de doublon.
- **Vérification des places :** Si aucune place n'est restante lors de l'acceptation (`UC-08`), la demande reste *En attente* et l'organisateur est notifié.
- **Acceptée :** Si des places sont toujours disponibles (`places disponibles > 0`), la demande est acceptée et l'utilisateur obtient l'accès au groupe de discussion avant la fin du processus.
- **Refusée :** Si l'organisateur refuse la demande (`UC-08`), celle-ci passe à l'état *Refusée* et le flux se termine.
