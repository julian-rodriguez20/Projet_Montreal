# Matrice de traçabilité — Turisty (Soumission 3)

Cette matrice relie chaque exigence fonctionnelle du [cahier des charges v0.2](./Cahier%20De%20Charges%20-%20SRS.md) à sa User Story, à son use case et aux modèles qui la représentent. Elle utilise les identifiants déjà présents dans les documents de l’équipe (FR-n, US-nn, UC-nn). Les stories marquées « ajoutée » sont définies dans le [backlog final](./Backlog_final.md). La méthode et un exemple de bout en bout (FR-10) sont expliqués à la section 6 du [dossier final](./Dossier_final_Turisty.pdf).

| Exigence | User Story | Use Case | Modèle(s) lié(s) | Statut / remarque |
|---|---|---|---|---|
| FR-1 Consulter les lieux | US-01 | UC-01 | Class : Catalogue, Attraction ; ERD : Attraction | Couvert par les modèles de données. Pas de fiche ni de diagramme dynamique. |
| FR-2 Rechercher et filtrer | US-02 | UC-02 | Fiche UC-02 ; Sequence 1 ; Communication ; Class : Catalogue.rechercher, Attraction.correspondAuxFiltres ; Wireframe : zone de recherche | Couvert. Critères d’acceptation dans le cahier (section 8). |
| FR-3 Détails d’un lieu | US-03 | UC-03 | Wireframe : aperçu d’une attraction ; Class : Attraction ; ERD : Attraction | Couvert. Le bloc « Suggestions » de la maquette n’a pas d’exigence. |
| FR-4 Compte et connexion | US-11 (ajoutée) | UC-09, UC-10 | Class : Compte (empreinteMotDePasse, authentifier) ; ERD : Compte | Story ajoutée. Ni diagramme dynamique ni maquette pour la connexion. |
| FR-5 Sauvegarder et modifier un programme | US-09 (ajoutée) | UC-11 | Class : Programme (ajouterEtape, retirerEtape), Etape (changerPosition) ; ERD : Programme, Etape | Story ajoutée. Ni fiche ni maquette. |
| FR-6 Créer une sortie | US-06 | UC-06 | Class : Sortie, association « organise » ; ERD : Sortie ; Object : sortie1 | Couvert par les modèles de données. Ni fiche ni diagramme dynamique. |
| FR-7 Signaler un message | US-12 (ajoutée) | UC-13 | Class : Message.signaler, Signalement ; ERD : Signalement ; Wireframe : signalement d’un message | Story ajoutée. Traitement par l’administrateur : voir FR-12. |
| FR-8 Générer un programme (coût, budget restant) | US-04, US-05 | UC-04, UC-05, UC-17 | Fiche UC-05 ; Class : Programme (generer, calculerCout, calculerBudgetRestant), Etape ; ERD : Programme, Etape, Attraction | Couvert par la fiche et les données. Pas de diagramme dynamique ni de maquette. Règle de coût à confirmer. |
| FR-9 Demander à rejoindre une sortie | US-07 | UC-07 | AS-IS et TO-BE ; State Diagram ; Class : Sortie.demanderParticipation, Demande ; ERD : Demande | Couvert. Pas de fiche UC-07 ni de maquette. |
| FR-10 Accepter ou refuser une demande | US-08 | UC-08 | Fiche UC-08 ; Sequence 2 ; State ; Object ; AS-IS et TO-BE ; ADR-01 ; Class : Sortie.traiterDemande, Demande.accepter, Demande.refuser | Couvert par le plus grand nombre de modèles. Pas de maquette. |
| FR-11 Discussion de groupe | US-10 (ajoutée) | UC-12 | Class : Message.publier, Sortie.autoriseDiscussion ; ERD : Message ; Wireframes : messagerie de groupe (ordinateur et mobile) | Story ajoutée. Accès limité à l’organisateur et aux membres acceptés. |
| FR-12 Administration | US-13 (ajoutée) | UC-14, UC-15, UC-16 | Class : Catalogue.ajouterLieu, Catalogue.modifierLieu, Compte.modifierRole, Signalement.traiter | Story ajoutée. Ni fiche, ni diagramme dynamique, ni maquette. |
| NFR-2 Mots de passe sécurisés | US-11 | UC-09, UC-10 | ERD : Compte.EmpreinteMotDePasse ; Class : Compte.authentifier | Modèle prêt ; méthode de hachage à choisir à l’implémentation. |

## Notes

- **Sources des identifiants.** FR-1 à FR-12, US-01 à US-08 et NFR-1 à NFR-4 viennent du cahier des charges v0.2 ; UC-01 à UC-17 viennent du diagramme général de cas d’utilisation ; les classes, les opérations et les tables sont lues dans le [Class Diagram](./diagrammes/Turisty_Classdiagram.png) et l’[ERD](./diagrammes/Turisty_ERD.drawio%201.png).
- **Stories ajoutées.** US-09 à US-13 sont citées dans la section 7 du cahier (correspondance entre backlog et use cases) mais ne sont pas définies dans le backlog. Elles sont définies dans le backlog final à partir de FR-4, FR-5, FR-7, FR-11 et FR-12. À valider par le responsable du cahier (Julian).
- **Colonne « Statut / remarque ».** Elle dit ce qui est couvert et ce qui manque : fiche détaillée, diagramme dynamique, maquette.
- **Exigences non fonctionnelles.** Seule NFR-2 a une ligne, parce qu’elle a un modèle précis (EmpreinteMotDePasse). NFR-1, NFR-3 et NFR-4 n’ont pas de modèle dans cette soumission.
