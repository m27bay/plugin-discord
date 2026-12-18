---
name: installer
description: Installe dans le dépôt courant les workflows de notification Discord (mise en prod, PR) par une PR, et vérifie leurs secrets de webhook (DISCORD_WEBHOOK_PROD, DISCORD_WEBHOOK_PR).
argument-hint: "[prod|pr|tout]"
disable-model-invocation: true
---

# Installer Discord dans un dépôt

Modèles fournis à côté de ce SKILL.md :
- `notif-prod.yml` : à chaque push sur la branche de prod, liste les sujets `feat:` livrés depuis le push précédent ; secret `DISCORD_WEBHOOK_PROD` ;
- `notif-pr.yml` : à chaque PR ouverte ou passée de brouillon à prête à relire, annonce son titre, son auteur et son lien ; secret `DISCORD_WEBHOOK_PR`.

## 1. État
1. `<repo>` = `gh repo view --json nameWithOwner,defaultBranchRef`. Arrête-toi si ce n'est pas un dépôt GitHub.
2. Choix des workflows : `$ARGUMENTS` (`prod`, `pr` ou `tout`) ; sinon demande. Pour `prod`, la branche de prod vient de la section `## Workflow tickets` du CLAUDE.md (« Branche de prod ») ; sinon demande-la.
3. Ignore un workflow déjà présent dans `.github/workflows/` du dépôt : signale-le sans l'écraser.
4. Secrets : `gh secret list -R <repo>`. Note, pour chaque workflow choisi, si son secret manque.
5. Restes d'une ancienne version : signale un `.github/workflows/annonce-discord.yml` ou un secret `DISCORD_WEBHOOK`, qui ne servent plus. Ne les supprime pas toi-même ; donne les commandes à l'utilisateur (`git rm` du fichier dans la PR s'il le veut, `gh secret delete DISCORD_WEBHOOK -R <repo>`).

## 2. Ajout
1. Travaille dans un worktree partant de la branche par défaut à jour (`git fetch origin`), sur une branche `chore/discord`. Si le projet a une section `## Workflow tickets` avec une branche de base, pars de celle-ci.
2. Copie les modèles choisis dans `.github/workflows/`. Pour `notif-prod.yml`, remplace `branches: [main]` par la branche de prod du dépôt si elle diffère.
3. Commit `chore: workflows Discord (notification de prod, notification de PR)` (adapté au choix), puis montre le diff et demande avant de pousser et d'ouvrir la PR vers la branche de départ.

## 3. Secrets
Un webhook Discord = un salon : un webhook pour les mises en prod, un pour les PR. Sans son secret, un workflow échoue à l'envoi.

Ne demande jamais l'URL d'un webhook et ne la tape jamais : elle est secrète. Pour chaque secret manquant, donne à l'utilisateur la marche à suivre :
1. Discord : Paramètres du salon voulu › Intégrations › Webhooks › Nouveau webhook › Copier l'URL.
2. Dans un terminal : `gh secret set <SECRET> -R <repo>`, puis coller l'URL quand `gh` la demande.

## 4. Rapport
PR ouverte, workflows ajoutés ou ignorés, secrets présents ou à créer, restes d'ancienne version. Rappelle que `notif-prod.yml` ne part qu'au prochain push sur la prod, et que `notif-pr.yml` ne part qu'aux PR ouvertes une fois le workflow sur la branche par défaut (GitHub lit les workflows `pull_request_target` sur la branche de base).
