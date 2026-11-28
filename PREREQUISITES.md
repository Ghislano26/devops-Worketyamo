# 📋 Prérequis : matrice des modules

Cette page rassemble en **un seul tableau** les prérequis de chaque module. Elle est dérivée des sections « Prérequis » des README de modules (source de vérité) ; en cas de divergence, c'est le README du module qui fait foi.

Pour choisir un enchaînement adapté à votre objectif, voir les [parcours recommandés](./PARCOURS-RECOMMANDES.md). Pour le diagramme de dépendances, voir le [README racine](./README.md#-prérequis).

## Comment lire ce tableau

- **Obligatoires** : modules à avoir **terminés** avant d'ouvrir celui-ci. Sans eux, les cours supposent des notions que vous n'avez pas et les ateliers échouent ou deviennent incompréhensibles. Seuls les prérequis **directs** sont listés : ils impliquent leurs propres prérequis (exemple : le module 09 exige le 08, qui exige lui-même 04 et 06).
- **Recommandés** : modules qui **facilitent** la compréhension ou enrichissent les exercices, sans bloquer. On peut les sauter en connaissance de cause, ou les suivre en parallèle.
- **Public** : niveau attendu à l'entrée. *Tous* = débutant accepté ; *Intermédiaire* ; *Avancé* ; *Senior* = profil DevOps confirmé.
- **Durée** : estimation **indicative** en heures pour lire les cours et réaliser les ateliers, hors dépannage et hors révisions. Elle n'a pas été mesurée sur des apprenants : comptez 30 à 50 % de plus si vous découvrez les outils.
- **Optionnel** : *Oui* = le module peut être omis sans casser le reste du cursus ; *Non* = il fait partie du socle ou d'un enchaînement obligatoire.
- L'ordre **pédagogique** n'est pas l'ordre des dossiers : les modules 12 à 18 se lisent avant les modules 10 et 11. Voir la [note de numérotation](./README.md#parcours-recommande).

## Matrice

| Module | Obligatoires | Recommandés | Public | Durée | Optionnel |
|---|---|---|---|---|---|
| [00 Installation](./00-installation-ubuntu-vm/README.md) | — | — | Tous | 1 h | Non |
| [01 Linux fondamentaux](./01-linux-fondamentaux/README.md) | 00 | — | Tous | 4 h | Non |
| [02 Linux intermédiaire](./02-linux-intermediaire/README.md) | 00, 01 | — | Intermédiaire | 4 h | Non |
| [03 Linux avancé](./03-linux-avance/README.md) | 00, 01, 02 | — | Avancé | 5 h | Non |
| [04 Linux expert](./04-linux-expert/README.md) | 00, 01, 02, 03 | — | Avancé | 5 h | Non |
| [05 Outils DevOps](./05-devops-outils/README.md) | 00, 01, 02 | 03, 04 | Intermédiaire | 3 h | Oui (si Git, Docker et CI/CD sont déjà connus) |
| [06 Réseaux DevOps](./06-reseaux-devops/README.md) | 00, 01, 02, 03 | 04 (atelier 03) | Intermédiaire | 6 h | Non |
| [07 Git branching](./07-git-branching-interactif/README.md) | 01 | 05 | Intermédiaire | 6 h | Non |
| [08 Docker approfondi](./08-docker-approfondi/README.md) | 04, 06 | 05 | Intermédiaire | 8 h | Non |
| [09 Kubernetes approfondi](./09-kubernetes-approfondi/README.md) | 04, 06, 08 | — | Avancé | 12 h | Non |
| [10 Monitoring et observabilité](./10-monitoring-observabilite/README.md) | 04, 06, 08, 09 | 12 à 16 | Avancé | 10 h | Non |
| [11 SRE](./11-sre-pratiques/README.md) | 04, 06, 07, 09, 10, 12 | 13 à 16 | Avancé | 8 h | Non |
| [12 CI/CD](./12-cicd/README.md) | 07, 08, 09 | 05 | Avancé | 10 h | Non |
| [13 IaC (Terraform, Ansible)](./13-iac/README.md) | 04, 06, 07, 12 | notions de cloud | Avancé | 9 h | Non |
| [14 Cloud AWS](./14-cloud-aws/README.md) | 04, 06, 08, 13 | 09 | Avancé | 8 h | Non |
| [15 GitOps (Argo CD)](./15-gitops-argocd/README.md) | 09, 12, 13 | — | Avancé | 8 h | Non |
| [16 DevSecOps](./16-devsecops/README.md) | 08, 09, 12, 15 | — | Avancé | 8 h | Non |
| [17 Platform Engineering](./17-platform-engineering/README.md) | 09, 12, 15, 16 | 13, 14 | Senior | 6 h | Oui |
| [18 FinOps](./18-finops/README.md) | 09, 14 | 10, 17 | Senior | 5 h | Oui |

**Durée cumulée** de la liste complète : environ **126 h**. Un enchaînement plus court est proposé dans chaque [parcours](./PARCOURS-RECOMMANDES.md).

## Modules optionnels

| Module | Pourquoi il est optionnel | Quand le suivre |
|---|---|---|
| **05 Outils DevOps** | Introduction à Git, Docker et CI/CD ; les modules 07, 08 et 12 les approfondissent | Si Git, Docker ou le CI/CD sont nouveaux pour vous. Sinon, passez directement à 07 |
| **17 Platform Engineering** (*senior*) | Suppose la chaîne complète livraison, GitOps et sécurité ; vise la conception de plateformes internes | Si vous évoluez vers un rôle de Platform Engineer, ou si votre organisation construit un portail développeur |
| **18 FinOps** (*senior*) | Spécialisation coûts cloud ; ses ateliers installent eux-mêmes Prometheus | Si vous devez répartir et réduire des coûts cloud. **Attention** : il exige le module 14 (Cloud AWS), donc aussi le 13 (IaC) |

Aucun autre module n'est optionnel dans le cursus complet. Un module peut toutefois être **hors parcours** : par exemple, les parcours A et B n'incluent pas 14 (Cloud AWS). C'est un choix d'objectif, pas une dispense.

## Cas particuliers à connaître

- **Le 16 exige le 15, qui exige le 13.** DevSecOps n'est donc pas atteignable directement depuis le socle : il faut passer par IaC (13) et GitOps (15).
- **Le 17 exige le 16.** Platform Engineering vient après DevSecOps.
- **Le 11 exige le 10.** Les SLO se mesurent avec Prometheus (« indispensable » dans le README du module).
- **Le module 11 et la liste 13 à 16** : le README racine les cite comme prérequis de l'étape Fiabilité, tandis que le README du module 11 ne les exige pas. Ils sont classés ici en « recommandés ».
- **Machine d'exécution** : les modules 01 à 04 s'exécutent sur la VM Rocky 9 ; les modules 08 à 18 sur Killercoda (Ubuntu). Voir le [guide de l'environnement](./GUIDE-ENVIRONNEMENT.md).
