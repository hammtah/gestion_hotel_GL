## Les acteurs
Directeur
Client
Personnel
## Les fonctions
| Fonction                      |
| ----------------------------- |
| Reserver Chambre              |
| Payer Reservation             |
| Calculer Montant à payer      |
| Payer Service                 |
| Annuler Reservation           |
| Ajouter Client                |
| Modifier Client               |
| Demander Service              |
| Ajouter Personnel             |
| Modifier Personnel            |
| Ajouter Chambre               |
| Modifier info chambre         |
| Generer Recette               |
| Consulter Réservations        |
| Ajouter Services              |
| Traiter un Service            |
| Se connecter comme client     |
| Se connecter comme Directeur  |
| Se connecter comme Personnel  |
| Chercher Chambres disponibles |

## Les intentions d'acteurs 

|     | Fonction                      | Intention d'acteur     | Acteur                       |
| --- | ----------------------------- | ---------------------- | ---------------------------- |
|     | Chercher Chambres disponibles | Chercher chambre       | Client, Personnel            |
|     | Reserver Chambre              | Reserver Chambre       | Client, Personnel            |
|     | Payer Reservation             | Effectuer paiement     | Client, Personnel            |
|     | Calculer Montant à payer      | Effectuer paiement     | Client, Personnel            |
|     | Payer Service                 | Effectuer paiement     | Client, Personnel            |
|     | Annuler Reservation           | Annuler Reservation    | Client, Personnel            |
|     | Ajouter Client                | Gérer Client           | Personnel, Directeur         |
|     | Modifier Client               | Gérer Client           | Personnel, Directeur         |
|     | Demander Service              | Demander Service       | Client                       |
|     | Ajouter Personnel             | Gérer Personnel        | Directeur                    |
|     | Modifier Personnel            | Gérer Personnel        | Directeur                    |
|     | Ajouter Chambre               | Gérer Chambre          | Directeur                    |
|     | Modifier info chambre         | Gérer Chambre          | Directeur                    |
|     | Generer Recette               | Génerer Factures       | Directeur                    |
|     | Consulter Réservations        | Consulter Réservations | Directeur, Personnel         |
|     | Ajouter Services              | Gestion service        | Directeur                    |
|     | Traiter un Service            | Traitement service     | Personnel                    |
|     | Se connecter comme client     | Se connecter           | Directeur, Personnel, Client |
|     | Se connecter comme Directeur  | Se connecter           | Directeur, Personnel, Client |
|     | Se connecter comme Personnel  | Se connecter           | Directeur, Personnel, Client |
## Diagramme de Use Case
![[Pasted image 20251116013124.png]]

## Description Haut niveau de use case "Chercher Chambres" (n'est pas encore completé )

| Actions acteur                                                           | Réponse système                                                 |
| ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| 1. Le réservant saisie la date et durée de réservation et nombre de lits | 2. le systeme envoie les chambres disponibles pour ces critères |
%% 
XP4nRiCm34LtdO87Q8Qk7eeOQOOk7HgWkoonA06RCYHPG6vKdqCNoq_Wn0bQe1maGfzyduIsATkOfw4trkKGwQFEYMEnciq8GPoCoEbmJBd-36pCMa2RbzjxGmShIIBjtjwVoDlCEATOPyP5hXS640vI8AsqQ_A8-gnpb2_XICNsuYNNcJmdya4Ln6G8eG6WK51qez4I--U6NfTQ4hr0bYvMV-cySuRrkbD3UotX2AhxjaCNpwwIng3IzK1u_ht3FyEq6AQTtAHyHTuH7sVw4x-5ZEyv0G00 %%
![[Pasted image 20251117102544.png]]
**Scénarios altérnatifs:** 
A0: Aucune chambre n'est disponible 
	L'enchainement A1 démarre de l'étape 3 du scénario nominal
	A1-3: le systeme affiche les chambres non disponibles répondant à ses critères avec la date où ils seront disponibles.
**Scénarios d'exceptions:**
E0: Données invalides
  Envoyer message d'erreur 
## Description Haut niveau de use case "Réserver Chambre"

Nom du Use Case: Reserver Chambre
Acteur principal: Client, Personnel
Description: Effectuer et payer une réservation émise par un  réservant (qui peut être un client ou un personnel) d'une chambre disponible pendant la durée choisie
Préconditions: réservant  authentifié
Postconditions: Reservation a été effectuée et payée
Scénario Nominal:

| Actions acteur                                                         | Réponse système                         |
| ---------------------------------------------------------------------- | --------------------------------------- |
| 1. Le réservant choisit une chambre avec la durée, date de réservation | 2. Le systeme envoie le montant à payer |
| 3. Le réservant effectue le paiement                                   | 4. Le systeme génere une facture        |

**Scénarios altérnatifs:** 

A1: Le client n'existe pas 
	 L'enchainement A1 démarre de l'étape 2 du scénario nominal
	 A1-2: Le systeme redirige le client vers la page d'inscription
	 on continue à l'étape 2 du scénario nominal.

**Scénarios d'exceptions:**
E1: Chambre indisponible
  Envoyer message d'erreur 
## Diagramme de séquence Système de use case "Réserver Chambre"


[![](https://img.plantuml.biz/plantuml/svg/TP4zJiGm48Nxd68wG8A2TWkq24Nq8D6klCv4Er8ojcmdshqD9Jc7ByRp_WM9JOhOiMVUz-Pb7PC9QUYxojZa0dtaAN8OZQRAuqAiUEpfyn1J_kcvgkO2Udgvdg_eRUSaIjZOdUctWU_FwoCrGyXJMKt2sue-59IC-9nbBnjepf9VUGhI2WVgxdWlSAgMgM6odJ0CgeE46t5_rI4yhyzmSwmWqNDVgbWRAWr_KNIBrKZqJcKhdQGy7N6dKPPuTU6TIW2yj7Ty2mdc7E2AQXtT0NgzqsAIyZTvWuF5bEksPPi6j7WZt9SK5iNVywIO2hKj0XymGCF_ar_39Nx_Bm00)](https://editor.plantuml.com/uml/TP4zJiGm48Nxd68wG8A2TWkq24Nq8D6klCv4Er8ojcmdshqD9Jc7ByRp_WM9JOhOiMVUz-Pb7PC9QUYxojZa0dtaAN8OZQRAuqAiUEpfyn1J_kcvgkO2Udgvdg_eRUSaIjZOdUctWU_FwoCrGyXJMKt2sue-59IC-9nbBnjepf9VUGhI2WVgxdWlSAgMgM6odJ0CgeE46t5_rI4yhyzmSwmWqNDVgbWRAWr_KNIBrKZqJcKhdQGy7N6dKPPuTU6TIW2yj7Ty2mdc7E2AQXtT0NgzqsAIyZTvWuF5bEksPPi6j7WZt9SK5iNVywIO2hKj0XymGCF_ar_39Nx_Bm00)

## Diagramme de classe d'analyse

[![](https://img.plantuml.biz/plantuml/svg/XLJBRjim4BppAmWV2nXehqKF2Me4pQKmwlO3rk8sNeGFWLm5GTlyUscR5DUKa-YccTKEPxYhcyGGUN9MfKVo8qHmUh2GqYrpfFt4U3y4lwC_g3ygTMBq5cCAtgF-gtH-rfgC_gp9StdrmUNtNVxUFnHeZ7W5HGTaUv3HudW8kNr73EGRz58FyzKIUfwFuYU7CHHmMLsFRkSF7EIIOR9ufNf34GV6AURg6Vo12UCJC0Kl0f2epC80uoMtoOWWDvX3Ni9trDNcU-AfMTAw6jvNJwa8jsWEuFOH-smAAayvHdhUGlm-qL7Xjmt0KZO9sIpSyiaNw0tkiZiQv3WKOf54mzzqDWiiErVadNapc8P8Oucy6qLw_kM9WKuXdCss0G529mUAp0prRWGXxBZW6NoVeqC-18Coo2Pw1mDFKTgiI2_PyANYpy1Wbuw-1HRZJkRy_av-O2Acj5Z19xBTeip_WY__rkkoZ1quxro7pzkbLDdNrQULpiJgmqfkcPBxS-IE9Rco3F8btJfS3gVgPbNqgHMlzAct_1fVhaJLlHATJr6hAv9dGjsWDyTVxty0)](https://editor.plantuml.com/uml/XLJBRjim4BppAmWV2nXehqKF2Me4pQKmwlO3rk8sNeGFWLm5GTlyUscR5DUKa-YccTKEPxYhcyGGUN9MfKVo8qHmUh2GqYrpfFt4U3y4lwC_g3ygTMBq5cCAtgF-gtH-rfgC_gp9StdrmUNtNVxUFnHeZ7W5HGTaUv3HudW8kNr73EGRz58FyzKIUfwFuYU7CHHmMLsFRkSF7EIIOR9ufNf34GV6AURg6Vo12UCJC0Kl0f2epC80uoMtoOWWDvX3Ni9trDNcU-AfMTAw6jvNJwa8jsWEuFOH-smAAayvHdhUGlm-qL7Xjmt0KZO9sIpSyiaNw0tkiZiQv3WKOf54mzzqDWiiErVadNapc8P8Oucy6qLw_kM9WKuXdCss0G529mUAp0prRWGXxBZW6NoVeqC-18Coo2Pw1mDFKTgiI2_PyANYpy1Wbuw-1HRZJkRy_av-O2Acj5Z19xBTeip_WY__rkkoZ1quxro7pzkbLDdNrQULpiJgmqfkcPBxS-IE9Rco3F8btJfS3gVgPbNqgHMlzAct_1fVhaJLlHATJr6hAv9dGjsWDyTVxty0)


## Contrats d'opérations

Opération: **Chercher Chambres Disponibles**
Référence: Use case **Chercher Chambres**
Résponsabilité: Vérifier la validité des données, retourner la liste des chambres disponibles pendant la durée saisie.
Préconditions: le cin, durée et date sont saisies
Postconditions: une liste de chambres disponibles a été affichée
Execptions: A0, E0 

Opération: **Choisir Chambre**
Référence: Use case **Réserver Chambre**
Résponsabilité: Vérifier l'existance du client, vérifier la disponibilité de chambre et créer la réservation avec le status 'pending'.
Postconditions: 
	 Un objet ``Reservation``  `r` a été crée
	` r.status` a été mis à "pending" 
	 `r` a été associé au client et au chambre
	 Un message "Veuillez procedez au paiement " a été affiché
Exceptions: A1, E1

Opération: **Effectuer paiement**
Référence: Use case **Réserver Chambre**
Résoponsabilité:
## Diagramme de communication
Diagramme de communication pour l'opération **Choisir Chambre**

## Diagramme de classe de conception


