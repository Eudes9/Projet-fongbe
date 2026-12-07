# Règles de travail

## Suivi des tâches
- Toute tâche = une **issue** GitHub, assignée à une personne, rattachée au tableau **GitHub Projects** (À faire / En cours / En relecture / Fait).
- Un entretien terrain = une issue créée avec le modèle « Entretien ».

## Branches
- `main` est protégée : on n'y pousse jamais directement.
- Une branche par tâche :
  - `docs/<sujet>` — ex. `docs/framing-personas`
  - `field/<id>` — ex. `field/I03`
  - `brand/<sujet>` — ex. `brand/logo-v2`
  - `site/<sujet>` — ex. `site/hero-section`
- Chaque branche est fusionnée via une **pull request relue par l'autre fondateur**.

## Commits
Format : `type(périmètre): description courte`
- `docs(framing): add primary persona`
- `field(I03): add notes from coop interview`
- `docs(feasibility): estimate telecom costs`
- `brand: add banner v1`

Chacun commite son propre travail. La contribution des deux fondateurs doit être visible.

## Confidentialité — règle absolue
Ce dépôt est **public**. Ne jamais y mettre :
- noms, téléphones, e-mails, adresses des personnes rencontrées ;
- noms des organisations qui permettraient de les identifier ;
- enregistrements audio/vidéo d'entretiens ;
- formulaires ou preuves de consentement.

Ces éléments sont stockés **hors dépôt** (drive privé partagé entre fondateurs). Une erreur poussée reste dans l'historique Git : en cas de fuite, prévenir immédiatement l'autre fondateur.

## Zéro code produit
Aucun code du produit en T7. Le code d'expérimentation ASR (challenge Fongbe) vit dans un **dépôt séparé**. Seule la vitrine (`site/`) contient du HTML, comme support de promotion.
