# Portail MCI – maquette de test

Portail des services internes du Ministère du Commerce intérieur, en charge de la Formalisation de l'Économie. Le premier module sert à exprimer, valider et consolider les **besoins en matériel** du personnel.

> **Maquette de démonstration.** Les données sont fictives. Elles sont enregistrées uniquement dans le navigateur du testeur : deux testeurs ne voient pas les saisies l'un de l'autre.

## Se connecter
Sur la page de connexion, choisissez un compte de démonstration. Mot de passe : `demo2027`.

| Rôle | Compte | Ce qu'il peut faire |
|---|---|---|
| Agent | Rachelle ADJOVI (DRFM) | Saisir et suivre ses demandes |
| Superviseur de direction | Gildas KPOSSOU (DRFM) | Voir les agents de sa direction, valider ou renvoyer leurs demandes |
| Chargé de compte | Fabrice HOUNSOU (DRFM) | Tableau de bord, toutes les demandes, consolidé, campagnes, rapport Word, exports Excel et CSV |
| Administrateur | Euloge DOSSOU (DIP) | Utilisateurs et rôles, référentiels, journal d'activité, paramètres |

## Scénario de test conseillé
1. **Agent** : *Nouvelle demande* → renseigner l'équipement actuel → choisir du matériel → envoyer.
2. **Superviseur** : *Ma direction* → ouvrir la demande de Rachelle → la valider, ou la renvoyer avec un motif.
3. **Chargé de compte** : *Consolidé* → *Rapports et exports* → télécharger le rapport Word et le classeur Excel.
4. **Administrateur** : *Utilisateurs et rôles* → changer un rôle → vérifier la trace dans le *Journal d'activité*.

Pour revenir aux données d'origine : *Paramètres* (compte administrateur) → **Réinitialiser les données de démonstration**.

## Module « Suivi des tâches et des projets » (taches.html)
Accessible depuis l'accueil du portail, ou directement à l'adresse `/taches.html`. Choisissez un profil : agent, chef de service, directeur, superviseur général (directeur de cabinet ou Ministre) ou administrateur.
- La visibilité suit l'organigramme, défini par l'administrateur : supérieur principal et observateurs.
- Chaque tâche garde ses dates : création, assignation, échéance initiale, échéance en vigueur et clôture. Le nombre de reports est compté.
- Seul le supérieur peut reporter une tâche visible. L'agent soumet une demande motivée.
- Les tâches privées servent au suivi personnel. Elles sont plafonnées et invisibles pour les supérieurs.
- Tout utilisateur peut créer un projet, vide ou à partir d'un modèle (étude, atelier, campagne de contrôle, projet informatique). Les tâches du modèle sont créées et enchaînées automatiquement.
- Chaque tâche peut avoir des sous-tâches (l'avancement est calculé), des pièces jointes, des dépendances et une récurrence (hebdomadaire ou mensuelle : l'occurrence suivante est créée à la clôture).
- La date d'assignation peut être rétroactive, dans une limite réglable par l'administrateur (60 jours par défaut).
- Un centre de notifications signale les assignations, les reports, les commentaires et les tâches débloquées.
- La colonne « Charge » de *Mon équipe* pondère les tâches ouvertes par leur priorité.
- Les e-mails (assignations, relances, synthèses hebdomadaires) sont simulés dans *Administration › E-mails envoyés*.

## Publication
Chaque push sur `main` republie le site sur GitHub Pages (workflow `.github/workflows/pages.yml`).
À activer une seule fois : **Settings › Pages › Build and deployment › Source : GitHub Actions**.

## Étape suivante
Version de production : base de données Supabase avec les droits par rôle appliqués dans la base, authentification réelle, déploiement Vercel.
