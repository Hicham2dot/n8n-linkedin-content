# Génération de contenu LinkedIn avec n8n et un LLM

Un sujet ajouté dans Google Sheets devient, en une à deux minutes, un brouillon illustré dans Google Docs. Une personne le relit avant toute publication.

**Technologies :** n8n auto-hébergé, Docker, Gemini, Google Sheets, Google Drive, Google Docs, API REST Pixabay

<!-- À AJOUTER : lien vers la vidéo de démonstration -->
![Workflow n8n : de la nouvelle ligne Google Sheets au brouillon Google Docs, avec recherche d'image de secours](docs/workflow.png)

## Fonctionnement

```mermaid
flowchart TD
    A[Nouvelle ligne dans Google Sheets] --> B{Status vide ?}
    B -- non --> Z[Ligne ignorée]
    B -- oui --> C[Rédaction par Gemini]
    C --> D[Recherche d'une image sur Pixabay]
    D --> E{Image trouvée ?}
    E -- oui --> F[Téléchargement de l'image]
    E -- non --> G[Recherche de secours]
    G --> F
    F --> H[Enregistrement dans Google Drive]
    H --> I[Création du Google Docs]
    I --> J[Mise à jour du tableau : Completed + lien]
```

Le tableau `content_planner` sert à la fois d'entrée et de suivi :

| Colonne | Rempli par | Contenu |
|---|---|---|
| `Publish Date` | Vous | Date prévue, différente pour chaque ligne |
| `Topic` | Vous | Sujet à traiter |
| `Status` | Le workflow | `Completed` une fois le brouillon créé |
| `Draft Link` | Le workflow | Lien vers le Google Docs |

## Choix techniques

- **Relecture humaine.** Le workflow s'arrête au brouillon et ne publie rien sur LinkedIn.
- **Pas de double traitement.** Seules les lignes au `Status` vide sont traitées, et le statut est mis à jour à la fin.
- **Image de secours.** Pixabay ne renvoie rien pour les sujets très précis, ce qui arrêtait le workflow. Une seconde recherche, plus générale, prend alors le relais.
- **Prompt encadré.** Longueur limitée à 200 mots et consigne de ne pas inventer d'expérience ni de qualification.
- **Secrets hors du workflow.** Les clés sont stockées dans les credentials chiffrés de n8n, jamais dans le fichier JSON.
- **Accès local.** n8n n'écoute que sur `127.0.0.1`.

## Installation

Prérequis : Docker, un compte Google, une clé API Gemini et une clé API Pixabay.

1. Démarrez n8n, puis créez votre compte sur <http://localhost:5678> :

   ```bash
   docker compose up -d
   ```

2. Importez `exemples/content_planner.csv` dans un Google Sheets et nommez l'onglet `content_planner`.
3. Dans n8n, créez un workflow, puis importez `workflows/generation-contenu-linkedin.json` avec **Import from file**.
4. Ajoutez les credentials dans les nœuds :

   | Nœuds | Credential |
   |---|---|
   | `Google Sheets Trigger` | Google Sheets Trigger OAuth2 |
   | `Update row in sheet` | Google Sheets OAuth2 |
   | `Upload file` | Google Drive OAuth2 |
   | `Create a document`, `Update a document` | Google Docs OAuth2 |
   | `Message a model` | Google Gemini API |
   | `HTTP Request`, `Image de secours` | Query Auth, avec le nom `key` et votre clé Pixabay comme valeur |

5. Remplacez `ID_DE_VOTRE_GOOGLE_SHEET` et choisissez l'onglet dans `Google Sheets Trigger` **et** `Update row in sheet`. Les deux doivent viser le même tableau.
6. Remplacez `ID_DE_VOTRE_DOSSIER_DRIVE` dans `Create a document`.
7. Publiez le workflow, puis ajoutez une **nouvelle** ligne au tableau. Les lignes déjà présentes à la publication sont ignorées.

## Limites

Ce projet est un prototype fonctionnel, pas un service en production.

- Une ligne dont le traitement échoue n'est pas relancée automatiquement.
- La mise à jour retrouve la ligne par `Publish Date` : deux lignes ne doivent pas avoir la même date.
- L'image de secours est souvent la même.
- La qualité du texte n'est pas évaluée automatiquement.

## Pistes d'amélioration

- Relances automatiques et alerte en cas d'échec
- Identifiant unique par ligne à la place de la date
- Mots-clés d'image générés par le LLM
- Publication sur LinkedIn après validation humaine
