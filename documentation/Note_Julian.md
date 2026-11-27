# Turisty, Soumission 3 : note sur les diagrammes d'interaction

Membre 2, équipe The Avengers

Livrables : 03_Sequence_Diagram_1, 04_Sequence_Diagram_2 et 05_Communication_Diagram.

## But des diagrammes

Ces trois diagrammes montrent comment les acteurs et les classes de Turisty travaillent ensemble pour réaliser deux fonctionnalités importantes : la recherche de lieux et le traitement d'une demande de participation. Les scénarios viennent des fiches de cas d'utilisation de la Soumission 2. Les participants et les messages viennent du Class Diagram du Membre 1 (Sara).

## Cas d'utilisation choisis

Nous avons choisi UC-02 et UC-08 parce que ce sont des scénarios centraux de Turisty, qu'ils ont des alternatives claires et que leurs classes existent déjà dans le Class Diagram.

- Sequence Diagram 1 : UC-02 Rechercher et filtrer les lieux (US-02, FR-2). Participants : Visiteur, `:Catalogue`, `:Attraction`.
- Sequence Diagram 2 : UC-08 Gérer les demandes de participation (US-08, FR-10). Participants : Organisateur, `:Sortie`, `:Demande`, Membre inscrit.
- Communication Diagram : dérivé du Sequence Diagram 1 (UC-02).

## Sequence Diagram 1 : UC-02

Le visiteur, sans besoin de compte, lance une recherche avec ses filtres (budget, préférences, catégorie, tranche d'âge). `Catalogue.rechercher(criteres)` parcourt les lieux et appelle `Attraction.correspondAuxFiltres(criteres)` pour chacun, puis retourne la `Liste<Attraction>`.

Alternatives représentées :
- Budget négatif ou non numérique : Turisty indique le champ à corriger et la recherche n'est pas appliquée.
- Aucun lieu ne correspond : Turisty affiche un résultat vide et suggère de modifier les filtres.
- Une boucle `loop` représente l'appel répété pour chaque lieu du catalogue.

## Sequence Diagram 2 : UC-08

L'organisateur traite une demande « En attente » de sa propre sortie. `Sortie.traiterDemande(d, decideur, accepter)` vérifie la disponibilité des places avec `calculerPlacesDisponibles()`, puis appelle `Demande.accepter()` s'il reste des places. Le statut devient « Acceptée » et le membre reçoit une confirmation. La vérification des places au moment du traitement est nécessaire, car la disponibilité peut avoir changé depuis l'envoi de la demande.

Alternatives représentées (un `alt` principal à trois branches, avec un `alt` imbriqué dans la branche d'acceptation) :
- Celui qui traite n'est pas l'organisateur de la sortie : le traitement n'est pas autorisé.
- Refus (`accepter = faux`) : `Demande.refuser()`, statut « Refusée » et message de refus au membre.
- Acceptation (`accepter = vrai`) sans place disponible : l'acceptation est bloquée, la demande reste « En attente » et l'organisateur en est informé. Le membre ne reçoit pas de confirmation.

## Communication Diagram

Il reprend le scénario principal du Sequence Diagram 1, avec les mêmes participants et les mêmes messages, numérotés dans l'ordre :

1. `rechercher(criteres)`
  - 1.1 `*[pour chaque lieu] correspondAuxFiltres(criteres)`
  - 1.2 retour `bool`
2. retour de la `Liste de Attraction (résultats)` (affiché ainsi dans le diagramme pour éviter l'interprétation des chevrons `< >`)

Ce diagramme met l'accent sur les liens entre les objets plutôt que sur le temps. Les alternatives sont détaillées dans le Sequence Diagram 1, alors elles ne sont pas répétées ici.

## Choix de modélisation

- Il n'y a pas de participant « interface ». L'acteur envoie ses messages directement aux classes du Class Diagram.
- Les validations et les cas d'exception sont des fragments `alt` avec des conditions entre crochets. Nous n'avons donc pas inventé d'opérations qui n'existent pas dans le Class Diagram.
- La confirmation et le refus envoyés au membre sont des messages de retour. Il n'y a pas de classe de notification, car ce n'est pas dans la portée du projet.
- Les places sont vérifiées une seule fois au moment du traitement, dans `Sortie.traiterDemande()`. Ajouter une vérification supplémentaire dans `Demande` créerait un aller-retour Sortie, Demande, Sortie sans rien ajouter à UC-08.
- Aucun message ne représente un paiement, une réservation ou du temps réel.

## Cohérence avec le Class Diagram

Chaque message utilise une opération qui existe dans le Class Diagram : `Catalogue.rechercher()`, `Attraction.correspondAuxFiltres()`, `Sortie.traiterDemande()`, `Sortie.calculerPlacesDisponibles()`, `Demande.accepter()` et `Demande.refuser()`.