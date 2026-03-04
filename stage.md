#####* HELLO Ms fadoua####* 
### Vision

Le système a pour objectif de gérer les stages des étudiants.

Il permet :

- aux étudiants de chercher un stage
- aux entreprises de publier des offres
- aux enseignants de valider les stages
- à l’administration de gérer les comptes

Le but est de simplifier le processus de stage et centraliser toutes les informations.
# Stakeholders

| Acteur | Rôle | Priorité |
|--------|------|----------|
| Étudiant | Cherche et postule à un stage | Haute |
| Enseignant | Valide les stages | Haute |
| Entreprise | Publie des offres | Moyenne |
| Administration | Gère les comptes | Moyenne |
# Glossaire

- **Stage** : Travail en entreprise pour les étudiants
- **Offre de stage** : Proposition publiée par une entreprise
- **Candidature** : Demande envoyée par un étudiant
- **Validation** : Acceptation par l’enseignant
- **Affectation** : Attribution finale du stage
- # Exigences Fonctionnelles

## FR-01
Description : Le système permet à l’étudiant de voir les offres.
Raison : Trouver un stage.
Critère : La liste des offres s’affiche correctement.

## FR-02
Description : Le système permet à l’étudiant de postuler.
Raison : Envoyer une candidature.
Critère : Message de confirmation affiché.

## FR-03
Description : Le système permet à l’enseignant de valider une offre.
Raison : Contrôle pédagogique.
Critère : Le statut devient "Validé".

## FR-04
Description : Le système notifie l’étudiant si sa candidature est acceptée ou refusée.
Raison : Informer l’étudiant.
Critère : Notification visible dans le compte.
# Exigences Non Fonctionnelles

## NFR-01 (Performance)
Le système doit répondre en moins de (5) secondes.

## NFR-02 (Sécurité)
Les utilisateurs doivent se connecter avec un login et mot de passe.

## NFR-03 (Disponibilité)
Le système doit être disponible 99% du temps.

## NFR-04 (Compatibilité)
Le système fonctionne sur Chrome et Firefox.
# Contraintes

## Contraintes organisationnelles
- Une offre doit être validée par un enseignant avant d’être visible.

## Contraintes techniques
- Le système doit être basé sur une architecture client-serveur.

## Contraintes réglementaires
- Les données personnelles doivent être protégées (respect du RGPD).