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

## Publication
Chaque push sur `main` republie le site sur GitHub Pages (workflow `.github/workflows/pages.yml`).
À activer une seule fois : **Settings › Pages › Build and deployment › Source : GitHub Actions**.

## Étape suivante
Version de production : base de données Supabase avec les droits par rôle appliqués dans la base, authentification réelle, déploiement Vercel.
