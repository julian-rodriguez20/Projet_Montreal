# Justification du diagramme de class(Sara) — Turisty

## 1 Ce que représente notre travail

On a repris le SRS v0.2, les cas UC-02, UC-05 et UC-08 et notre ERD de la soumission 2. On propose une version plus précise des données et des classes pour que les autres membres puissent utiliser les mêmes noms dans leurs diagrammes.

L’ERD conserve les faits à enregistrer. Dans le diagramme de classes, on ajoute les responsabilités et les opérations. 


## 2 Les classes et leurs responsabilités

Compte identifie le membre et permet de vérifier son rôle. L’organisateur est un compte qui organise une sortie. On n’a donc pas créé une classe Organisateur ni un héritage qui changerait selon la sortie.

Attraction représente un lieu du catalogue, y compris une activité, un restaurant ou un hébergement. Catalogue regroupe l’accès aux lieux, permet la recherche sans compte et porte les actions de gestion du catalogue. Il s’agit d’une classe logicielle, pas d’une table supplémentaire.

Interet permet d’associer plusieurs intérêts à un lieu et de conserver ceux retenus pour un programme. Son libellé n’est pas recopié dans chaque étape.

Programme garde le budget et les besoins du séjour. Il génère ses étapes à partir du catalogue et calcule son coût. Etape indique le lieu prévu, le jour, sa position et la quantité facturable. Elle calcule le coût de ce choix.

Sortie connaît son organisateur, son activité et sa capacité. Elle vérifie les demandes et les autorisations de discussion. Demande conserve son statut et contrôle ses changements. Sortie.traiterDemande coordonne la décision et appelle accepter ou refuser seulement après les vérifications.

Message représente une publication du groupe lié à une sortie. Signalement relie un membre au message signalé et conserve le traitement du signalement. Seul un administrateur peut le traiter.

## 3 Pourquoi les relations existent

Un Compte peut avoir zéro ou plusieurs programmes. Chaque Programme appartient à un Compte. Un Programme en préparation peut être vide en mémoire ; lorsqu’on le sauvegarde, il contient au moins une Etape.

Chaque Etape appartient à un Programme et référence une Attraction. Une Attraction peut être utilisée dans plusieurs étapes. On ne recopie pas son nom, son adresse et son prix dans chaque programme.

Un Compte peut organiser zéro ou plusieurs sorties. Chaque Sortie possède exactement un organisateur et une Attraction de catégorie Activité. Les autres catégories restent disponibles pour les programmes.

Un Compte peut envoyer plusieurs demandes pour des sorties différentes. Chaque Demande correspond à un Compte et à une Sortie. Le couple doit rester unique, même si la demande a été refusée.

Chaque Message appartient à une Sortie et à un auteur. Chaque Signalement concerne un Message et le Compte qui le signale. Les autorisations de lecture et de publication sont vérifiées avec la sortie.

Les intérêts sont plusieurs-à-plusieurs. Dans l’ERD, on utilise AttractionInteret et ProgrammeInteret. Dans les classes, les associations directes suffisent puisque ces liens ne portent pas d’autre information.



## 4 Les règles gardées et les corrections proposées

Les demandes gardent trois statuts : En attente, Acceptée et Refusée. Une demande en attente ne réserve aucune place. Une demande déjà traitée ne peut pas être traitée à nouveau.

Une sortie est ouverte si sa date et son heure sont futures. On n’ajoute donc pas de StatutSortie. La capacité exclut l’organisateur. Avant une acceptation, Sortie vérifie de nouveau les places et l’identité de l’organisateur. Sans place, la demande reste en attente.

On propose d’ajouter NbPersonnes et TrancheAgeSouhaitee au Programme, UnitePrix à Attraction, et Ordre et Quantite à Etape. On ajoute les intérêts et leurs tables de liaison pour représenter les préférences sans listes dans une cellule.

Quantite est le nombre d’unités facturées : pour un lieu à 10 $ par personne et trois personnes, elle vaut 3 ; pour une activité à 30 $ par groupe, elle vaut 1 ; pour un hébergement à 80 $ par nuit pour le groupe, elle vaut le nombre de nuits retenues. Ce sont des estimations, pas des réservations.

Le coût d’une étape est PrixEstime × Quantite. Le coût du programme est la somme des étapes et le budget restant est Budget − coût. Le nombre de personnes ne doit pas être multiplié une deuxième fois. Le catalogue fournit les prix estimés actuels ; on ne promet pas de figer un ancien devis.

Les propositions sur les quantités, la sauvegarde des critères et l’ordre des étapes doivent être confirmées par l’équipe. Elles précisent des besoins déjà présents, sans ajouter paiement, réservation ni messagerie privée.

## 5 La normalisation

Pour la première forme normale, on évite une colonne contenant « nature, culture, sport ». Chaque intérêt est dans Interet et chaque lien est dans une ligne de la table associative. On n’ajoute pas Interet1, Interet2 et Interet3.

Pour la deuxième forme normale, Demande a la clé composée IdSortie et IdCompte. Son statut dépend du couple entier. Le courriel reste dans Compte et la date de sortie dans Sortie. Les tables de liaison d’intérêts ne recopient pas le libellé de l’intérêt.

Pour la troisième forme normale, l’adresse et le nom du lieu restent dans Attraction ; Etape ne conserve que la référence. Changer l’adresse d’un lieu ne demande pas de corriger tous les programmes où il est utilisé.

On peut ajouter un lieu sans créer une sortie ni un programme. Supprimer une étape ne supprime pas les informations du lieu. On évite ainsi des anomalies d’insertion, de mise à jour et de suppression. 

## 6 Notre exemple de diagramme d’objets

 Sara organise une sortie du 10 décembre avec une place. Camille et Julian ont chacun envoyé une demande avant que cette place soit attribuée.

La demande de Massyl est Acceptée. Quand Alex tente d’accepter celle de Julian, le système calcule zéro place disponible. La demande de Julian reste En attente. On ne confirme pas sa participation.



