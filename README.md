# discord — plugin Claude Code

Notifications Discord d'un dépôt GitHub : mises en prod et pull requests, chacune dans son salon. Les webhooks restent dans des secrets GitHub : l'envoi passe toujours par un workflow GitHub Actions, jamais depuis le poste.

## Ce qui est envoyé

| Workflow | Quand | Message | Secret |
|---|---|---|---|
| `notif-prod.yml` | à chaque push sur la branche de prod | `# Mise en prod` et la liste des sujets `feat:` livrés depuis le push précédent ; rien sans `feat:` | `DISCORD_WEBHOOK_PROD` |
| `notif-pr.yml` | à l'ouverture d'une PR, ou quand un brouillon passe en prête à relire | `# PR ouverte`, numéro, titre, auteur et lien | `DISCORD_WEBHOOK_PR` |

Les mentions (`@everyone`, rôles, membres) sont toujours bloquées et les messages limités à 1 900 caractères.

## Installation

```
/plugin marketplace add m27bay/plugin-discord
/plugin install discord@plugin-discord
```

Prérequis : `gh` connecté (`gh auth login`).

## Mise en place dans un dépôt

1. Dans le dépôt, lance `/discord:installer tout` (ou `prod`, ou `pr`), puis fusionne la PR ouverte.
2. Dans Discord, crée un webhook par salon : Paramètres du salon › Intégrations › Webhooks › Nouveau webhook › Copier l'URL.
3. Enregistre chaque URL dans son secret ; `gh` la demande, elle n'apparaît nulle part :

```
gh secret set DISCORD_WEBHOOK_PROD -R <propriétaire>/<dépôt>
gh secret set DISCORD_WEBHOOK_PR -R <propriétaire>/<dépôt>
```

Sans son secret, un workflow échoue à l'envoi (run en rouge dans l'onglet Actions).

Bon à savoir :
- GitHub ne lit `notif-pr.yml` que sur la branche par défaut : il ne marche qu'une fois la PR d'installation fusionnée.
- `notif-prod.yml` n'annonce rien au premier push d'une branche ni après un force-push, faute de point de départ fiable.

## Mise à jour

```
/plugin marketplace update plugin-discord
```

Les workflows déjà copiés dans un dépôt ne changent pas : l'installeur n'écrase jamais un workflow existant. Pour passer à une nouvelle version, supprime l'ancien fichier de `.github/workflows/` puis relance `/discord:installer`.

Depuis la 2.0.0, plus d'annonce ni de secret `DISCORD_WEBHOOK` : dans un dépôt installé avant, supprime `.github/workflows/annonce-discord.yml` et le secret (`gh secret delete DISCORD_WEBHOOK -R <propriétaire>/<dépôt>`), et crée les deux secrets dédiés.

## Licence

[MIT](LICENSE)
