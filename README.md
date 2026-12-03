# 🐧 DevOps Worketyamo — Du terminal Linux au SRE

Bienvenue dans le **cursus DevOps de Worketyamo** : un parcours complet, en français, qui mène du **premier `ls` sur un serveur Linux** jusqu'aux **pratiques SRE** (SLO, incidents, chaos engineering), en passant par les réseaux, Git, Docker, Kubernetes et l'observabilité.

**Public visé** : étudiants, autodidactes et professionnels (admin système, développeurs, futurs DevOps/SRE) qui veulent apprendre à **administrer, déployer, observer et fiabiliser** des systèmes réels. Aucune connaissance préalable de Linux n'est exigée.

## 🚀 Commence ici

**Avant de lire le moindre cours, tu dois installer et configurer ton environnement.**

👉 **[📘 Guide complet de l'environnement (GUIDE-ENVIRONNEMENT.md)](./GUIDE-ENVIRONNEMENT.md)**

Tu vas **construire ta propre VM Rocky 9** à partir des fichiers fournis dans `environnement/`. Cela prend **15 à 30 minutes la première fois** (téléchargement de la box + provisioning). Toutes les étapes sont détaillées dans GUIDE-ENVIRONNEMENT.md.

Ce guide t'accompagne **de l'installation jusqu'aux cas avancés** :

- 📦 Installation pas-à-pas (VirtualBox + Vagrant, puis `make up` : la VM se construit toute seule)
- 🎯 Premier contact avec ta VM
- 🔄 Workflow quotidien (comment travailler efficacement)
- 💾 Snapshots et sauvegardes (ne jamais perdre son travail)
- 🛠️ Dépannage (tous les problèmes courants)
- 🚚 Migration et changement de machine
- ❓ FAQ et cheatsheet

**Compléments utiles** :

- 📓 **[Journal de bord](./environnement/journaux/README.md)** : tu documentes ton installation (livrable du cours)
- [📋 Cheatsheet des commandes](./environnement/CHEATSHEET.md) (à imprimer)
- [🎬 Scénarios concrets](./environnement/SCENARIOS.md) (situations réelles)

Sans cette étape, aucun atelier ne fonctionnera. Ne saute pas ce guide.

## 🎯 Parcours recommandés

Tu n'as pas besoin de tout suivre : choisis le parcours qui correspond à ton objectif. Détails, séquences et limites de chaque parcours : **[PARCOURS-RECOMMANDES.md](./PARCOURS-RECOMMANDES.md)**.

- **A. DevOps Junior (socle)** : 00 → 04, 06, 07, 08, 09, 12 (≈ 61 h).
- **B. SRE / Fiabilité** : socle A, puis 10 → 11, avec 13 → 15 → 16 en complément (≈ 104 h).
- **C. Cloud / Platform Engineer** : socle A, puis 13 → 14 → 15 → 16 → 17 (≈ 100 h).
- **D. DevSecOps** : socle A, puis 13 → 15 → 16 (≈ 86 h).
- **E. Complet** : 00 → 18 dans l'ordre pédagogique (≈ 126 h).

*Durées indicatives, non mesurées sur des apprenants.*

## 📋 Prérequis

Chaque module indique ce qu'il suppose acquis. La **[matrice complète des prérequis (PREREQUISITES.md)](./PREREQUISITES.md)** les rassemble : obligatoires, recommandés, public visé, durée estimée et caractère optionnel.

Dépendances entre modules (trait plein = obligatoire, pointillé = recommandé). Les numéros sont ceux des dossiers, pas l'ordre de lecture :

```mermaid
flowchart TD
    M00["00 Installation"] --> M01["01 Linux fond."]
    M01 --> M02["02 Linux interm."] --> M03["03 Linux avancé"] --> M04["04 Linux expert"]
    M03 --> M06["06 Réseaux"]
    M01 --> M07["07 Git"]
    M02 --> M05["05 Outils DevOps<br/>(optionnel)"]
    M05 -.-> M07
    M05 -.-> M08
    M04 --> M08["08 Docker"]
    M06 --> M08
    M08 --> M09["09 Kubernetes"]
    M04 --> M09
    M06 --> M09
    M07 --> M12["12 CI/CD"]
    M08 --> M12
    M09 --> M12
    M04 --> M10["10 Monitoring"]
    M09 --> M10
    M10 --> M11["11 SRE"]
    M12 --> M11
    M07 --> M11
    M12 --> M13["13 IaC"]
    M07 --> M13
    M13 --> M14["14 Cloud AWS"]
    M08 --> M14
    M13 --> M15["15 GitOps"]
    M12 --> M15
    M09 --> M15
    M15 --> M16["16 DevSecOps"]
    M12 --> M16
    M15 --> M17["17 Platform Eng.<br/>(senior, optionnel)"]
    M16 --> M17
    M13 -.-> M17
    M14 -.-> M17
    M14 --> M18["18 FinOps<br/>(senior, optionnel)"]
    M09 --> M18
    M10 -.-> M18
    M17 -.-> M18
```

Les prérequis déjà impliqués par un autre (exemple : 01 pour le 03) ne sont pas tous tracés pour garder le diagramme lisible : la matrice les détaille.

## 🧠 Philosophie pédagogique

- **Théorie avant pratique** : chaque atelier est précédé d'un cours qui explique le *pourquoi*, y compris le fonctionnement interne (inodes, namespaces, netfilter, TSDB…).
- **Pratique immédiate** : ateliers guidés sur *votre* serveur Rocky Linux 9 et ateliers **[Killercoda](KILLERCODA.md)** interactifs avec vérification automatique, sans rien installer.
- **Progression du débutant à l'expert** : chaque module s'appuie sur les précédents et ne répète pas les bases.
- **Console-first** : l'interface graphique est un confort, la console est le métier.
- **Scénarios réalistes** : on joue l'administrateur ou le SRE face à de vraies situations (panne, incident, migration, audit).
- **Défi quotidien** : le cursus Linux (modules 01 à 04) suit la philosophie du *Linux Upskill Challenge* : un jour = un cours + un atelier + un défi ([détails](RESTRUCTURATION-LUC.md)).

## 📊 Le cursus en un coup d'œil

| Module | Thème | Niveau | Nb cours | Nb ateliers | Killercoda |
|---|---|---|---|---|---|
| [00 — Installation de Rocky Linux 9 en machine virtuelle](00-installation-ubuntu-vm/README.md) | Installer son serveur d'entraînement | Débutant | — (3 guides) | 0 | — |
| [01 — Linux fondamentaux](01-linux-fondamentaux/README.md) | La console, les fichiers, les permissions | Débutant | 4 | 3 | 3 scénario(s) ⚠️ non déclarés |
| [02 — Linux intermédiaire](02-linux-intermediaire/README.md) | Processus, paquets, réseau de base, SSH | Intermédiaire | 4 | 4 | 2 scénario(s) ⚠️ non déclarés |
| [03 — Linux avancé](03-linux-avance/README.md) | Scripting, traitement de texte, LVM, durcissement | Avancé | 4 | 4 | 2 scénario(s) ⚠️ non déclarés |
| [04 — Linux expert](04-linux-expert/README.md) | Performance du noyau, namespaces et cgroups, journalisation | Expert | 4 | 3 | 1 scénario(s) ⚠️ non déclarés |
| [05 — Outils DevOps : Git, Docker et CI/CD](05-devops-outils/README.md) | Introduction à Git, Docker et CI/CD | Intermédiaire | 3 | 3 | — |
| [06 — Réseaux pour DevOps](06-reseaux-devops/README.md) | DNS, ports, routage et NAT, TLS, diagnostic | Intermédiaire à avancé | 5 | 4 | — |
| [07 — Git branching interactif](07-git-branching-interactif/README.md) | Git avancé avec exercices interactifs animés | Intermédiaire | 5 | 4 + 4 exercices interactifs | — |
| [08 — Docker approfondi](08-docker-approfondi/README.md) | Conteneurs : architecture, images, Dockerfile, réseau, Compose, sécurité | Intermédiaire à avancé | 6 | 0 | 3 scénario(s) ✅ |
| [09 — Kubernetes approfondi](09-kubernetes-approfondi/README.md) | Orchestration : architecture, workloads, réseau, stockage, configuration, scheduling, sécurité | Avancé | 7 | 0 | 3 scénario(s) ✅ |
| [10 — Monitoring & Observabilité](10-monitoring-observabilite/README.md) | Prometheus, PromQL, Grafana, Alertmanager, Loki, OpenTelemetry | Avancé | 7 | 0 | 4 scénario(s) ✅ |
| [11 — SRE : pratiques d'ingénierie de fiabilité](11-sre-pratiques/README.md) | SLO, incidents, postmortems, runbooks, chaos engineering, patterns de fiabilité | Avancé | 7 | 0 | 3 scénario(s) ✅ |
| [12 — CI/CD complet](12-cicd/README.md) | Pipelines as code, artefacts, tests, sécurité, déploiements progressifs, GitOps | Avancé | 8 | 0 | 4 scénario(s) ✅ |
| [13 — Infrastructure as Code (Terraform et Ansible)](13-iac/README.md) | Terraform / OpenTofu, Ansible, rôles et modules, bonnes pratiques IaC | Avancé | 7 | 0 | 3 scénario(s) ✅ |
| [14 — Cloud AWS](14-cloud-aws/README.md) | AWS : IAM, EC2/EKS/Lambda, VPC, S3/EBS/EFS, coûts et FinOps (ateliers LocalStack) | Avancé | 6 | 0 | 3 scénario(s) ✅ |
| [15 — GitOps avec Argo CD (approfondissement)](15-gitops-argocd/README.md) | Argo CD en profondeur, ApplicationSets, Kustomize et Helm, secrets, Flux CD | Avancé | 7 | 0 | 3 scénario(s) ✅ |
| [16 — DevSecOps (supply chain, signature, policy as code)](16-devsecops/README.md) | Supply chain, SBOM, signature (cosign), policy as code (Kyverno), secrets, durcissement CIS | Avancé | 6 | 0 | 3 scénario(s) ✅ |
| [17 — Platform Engineering (IDP, Backstage, Crossplane)](17-platform-engineering/README.md) | IDP, Backstage, Crossplane, golden paths, Team Topologies (module senior) | Senior | 6 | 0 | 2 scénario(s) ✅ |
| [18 — FinOps (OpenCost, rightsizing, gouvernance)](18-finops/README.md) | FinOps : allocation des coûts, OpenCost, rightsizing, gouvernance (module senior) | Senior | 5 | 0 | 2 scénario(s) ✅ |

> ℹ️ **Le tableau suit la numérotation des dossiers**, pas l'ordre pédagogique : les modules **12 (CI/CD)**, **13 (IaC)**, **14 (Cloud AWS)**, **15 (GitOps)**, **16 (DevSecOps)** puis **17 (Platform Engineering, module senior)** puis **18 (FinOps, module senior)** se lisent après Kubernetes (09) et avant Monitoring (10) et SRE (11) — voir le [parcours recommandé](#parcours-recommande).

> 🐧 **Où s'exécute chaque module ?** Les modules 01 à 04 s'exécutent sur la **VM Rocky 9** (`dnf`, `firewalld`, SELinux). Les modules 08 à 18 s'exécutent sur **Killercoda** (Ubuntu, outils conteneurisés).

*« Nb ateliers » compte les ateliers guidés (dossier `ateliers/`) ; les modules 08 à 18 proposent leurs ateliers **uniquement sur Killercoda**. « ⚠️ non déclarés » : voir la section [Ateliers Killercoda](#-ateliers-killercoda).*

<a id="parcours-recommande"></a>

## 🗺️ Parcours recommandé (ordre pédagogique)

L'ordre pédagogique recommandé est le suivant. **Attention** : les numéros de dossiers ne suivent pas strictement cet ordre (voir la note ci-dessous).

1. **Fondations** — Modules 00 à 04 : VM Rocky Linux 9 (Vagrant), Linux du débutant à l'expert.
2. **Réseaux** — Module 06 : DNS, ports, routage, TLS, diagnostic.
3. **Git et outils** — Module 05 (introduction à Git, Docker, CI/CD) puis module 07 : branching interactif.
4. **Conteneurs** — Module 08 : Docker approfondi.
5. **Orchestration** — Module 09 : Kubernetes approfondi.
6. **Livraison continue** — **Module 12** : CI/CD, pipelines, sécurité, stratégies de déploiement, GitOps.
7. **Infrastructure as Code** — **Module 13** : Terraform / OpenTofu et Ansible, rôles et modules, bonnes pratiques IaC.
8. **Cloud AWS** — **Module 14** : IAM, calcul, réseau VPC, stockage, coûts et FinOps ; ateliers avec LocalStack.
9. **GitOps** — **Module 15** : Argo CD en profondeur, ApplicationSets, Kustomize et Helm, secrets, Flux CD.
10. **DevSecOps** — **Module 16** : supply chain, SBOM, signature cosign, policy as code Kyverno, secrets, durcissement CIS.
11. **Platform Engineering** — **Module 17** (*module senior*, facultatif) : plateforme interne, Backstage, Crossplane, golden paths, Team Topologies.
12. **FinOps** — **Module 18** (*module senior*, facultatif) : allocation des coûts, OpenCost, rightsizing, gouvernance et KPI.
13. **Observabilité et fiabilité** — Modules 10 (Monitoring) puis 11 (SRE) : Prometheus, Grafana, Loki, OpenTelemetry, puis SLO, incidents, postmortems, chaos engineering.

```text
00 → 01 → 02 → 03 → 04 → 06 → 05 → 07 → 08 → 09 → 12 → 13 → 14 → 15 → 16 → 17 → 18 → 10 → 11
                                                      ▲    ▲    ▲    ▲    ▲    ▲    ▲
                                      CI/CD (12), IaC (13), Cloud AWS (14), GitOps (15), DevSecOps (16), Platform Engineering (17, senior) et FinOps (18, senior) : numéros de dossier, lus ici
```

> ⚠️ **Note sur la numérotation des dossiers**
> Les modules **CI/CD (12)**, **Infrastructure as Code (13)**, **Cloud AWS (14)**, **GitOps (15)**, **DevSecOps (16)**, **Platform Engineering (17)** et **FinOps (18)** portent des numéros élevés dans l'arborescence, mais ils se lisent **après Kubernetes (09) et avant Monitoring (10) et SRE (11)**, dans cet ordre : 12, 13, 14, 15, 16, 17 puis 18. Cette numérotation a été gelée pour éviter des renommages risqués de dossiers existants (liens, scénarios Killercoda, historique Git). **Fiez-vous à l'ordre pédagogique ci-dessus, pas au numéro du dossier.** La logique est simple : on livre d'abord (CI/CD, 12), on décrit et on provisionne l'infrastructure qui accueille la livraison (IaC, 13), on la déploie sur un cloud public (Cloud AWS, 14), puis on la **fait vivre en continu par GitOps** (Argo CD, 15), on **sécurise ce qui est déployé** (DevSecOps, 16), puis on la **transforme en plateforme en libre-service** (Platform Engineering, 17), puis on **maîtrise ses coûts** (FinOps, 18) : **on provisionne l'infra cloud, on la déploie, on l'observe**, on observe ensuite (Monitoring, 10), puis on définit la fiabilité à partir de ce qu'on observe (SRE, 11).

> 🎓 **Module senior.** Le module **17 (Platform Engineering)** s'adresse à des profils DevOps confirmés qui évoluent vers la conception de plateformes internes : il est **facultatif** pour un premier parcours, et l'on peut passer directement du module 16 au Monitoring (10).

> 🎓 **Module senior (18).** Le module **18 (FinOps)** s'adresse aux DevOps et Platform Engineers qui doivent comprendre, répartir et réduire les coûts cloud : il est **facultatif**, et ses ateliers installent eux-mêmes Prometheus (le module 10 reste recommandé en parallèle).

### Étape par étape

| Étape | Pourquoi à cet endroit ? | Prérequis | À la fin, vous saurez |
|---|---|---|---|
| **Fondations** (00 → 04) | Conteneurs, Kubernetes et observabilité reposent sur les processus, fichiers, permissions, réseau et cgroups du noyau | Aucun | Administrer un serveur Rocky Linux en SSH, scripter, durcir, diagnostiquer la performance, expliquer un conteneur au niveau du noyau |
| **Réseaux** (06) | La plupart des pannes ont une composante réseau ; Docker et Kubernetes en dépendent | Modules 01 à 03 | Diagnostiquer une panne DNS/TCP/TLS avec méthode |
| **Git et outils** (05, 07) | Tout ce qui suit est stocké, construit et déclenché depuis Git | Modules 00 à 02 | Travailler en équipe sans peur de l'historique |
| **Conteneurs** (08) | L'image est l'artefact de toute la chaîne de livraison | Modules 04, 06 | Construire, orchestrer et durcir des conteneurs |
| **Orchestration** (09) | La cible des déploiements | Modules 04, 06, 08 | Déployer, exposer et sécuriser sur un cluster |
| **Livraison continue** (12) | Une fois qu'on sait empaqueter et orchestrer, on **automatise la livraison** | Modules 07, 08, 09 | Pipelines as code, artefacts signés, CI sécurisée, canary, GitOps |
| **Infrastructure as Code** (13) | L'application livrée a besoin d'une infrastructure : on la **décrit**, la **provisionne** et la **configure** par du code | Modules 04, 06, 07, 12 | Terraform, Ansible, rôles et modules, pipeline IaC, dérive |
| **Cloud AWS** (14) | L'infrastructure décrite en code vit sur un **cloud public** : il faut comprendre ses briques (IAM, calcul, réseau, stockage) et son coût | Modules 04, 06, 08, 13 | IAM de moindre privilège, choix EC2/EKS/Lambda, VPC trois tiers, S3, FinOps ; pratique avec LocalStack |
| **GitOps** (15) | Livrer en continu par **réconciliation** : Git devient la source de vérité du cluster ; on approfondit Argo CD, les ApplicationSets et les secrets | Modules 09, 12, 13 | Argo CD en profondeur, selfHeal et prune, ApplicationSets, Kustomize/Helm, secrets, Flux |
| **DevSecOps** (16) | Ce qui est déployé en continu doit être **sûr** : on sécurise la chaîne d'approvisionnement, on signe, on impose des politiques et on durcit | Modules 08, 09, 12, 15 | SBOM et scan, signature cosign, politiques Kyverno, secrets, durcissement CIS |
| **Platform Engineering** (17, *module senior*) | Quand la chaîne complète devient trop lourde pour chaque équipe, on construit une **plateforme interne** en libre-service : portail, golden paths, API d'infrastructure | Modules 09, 12, 15, 16 | IDP, catalogue Backstage, Crossplane, golden paths, Team Topologies |
| **FinOps** (18, *module senior*) | Une plateforme qui grandit **coûte** : on alloue les coûts aux équipes, on les mesure dans Kubernetes et on les réduit sans dégrader le service | Modules 09, 14 (10 recommandé) | Étiquetage et showback, OpenCost, rightsizing, gouvernance et KPI de coût |
| **Observabilité** (10) | Une application livrée n'est pas maîtrisée : il faut la **mesurer** | Modules 04, 06, 08, 09 (12 à 16 recommandés) | Mesurer, visualiser, alerter, monitorer un cluster |
| **Fiabilité** (11) | Des **pratiques**, pas des outils : elles ne prennent sens qu'avec la livraison **et** l'observation | Modules 01 à 10 et 12 à 16 | Fixer des SLO, gérer un incident, écrire un postmortem, tester la résilience |

Pour chaque module : **lisez le cours, pratiquez l'atelier correspondant, puis passez au suivant**. Gardez les [cheatsheets](ressources/cheatsheets/commandes-linux.md) sous la main.

> 💡 **Conseil** : prenez un *snapshot* de la VM avant chaque atelier. En cas d'erreur, vous revenez en arrière en quelques secondes.

## 🎯 Catalogue détaillé des modules

*Les modules sont présentés dans l'**ordre pédagogique** : les modules 12 (CI/CD), 13 (IaC), 14 (Cloud AWS), 15 (GitOps), 16 (DevSecOps), 17 (Platform Engineering) et 18 (FinOps) figurent donc entre Kubernetes (09) et Monitoring (10).*

### [Module 00 — Installation de Rocky Linux 9 en machine virtuelle](00-installation-ubuntu-vm/README.md)

Le **serveur d'entraînement** de tout le cursus est une VM **Rocky Linux 9** (binaire-compatible RHEL 9), construite par chaque étudiant avec Vagrant (voir le Guide de l'environnement). Ce module décrit comment la **recréer manuellement** (VMware ou VirtualBox).

**Prérequis** : Aucun : un ordinateur avec 8 Go de RAM et 60 Go de disque libres.

**Guides** :

- [Guide d'installation de Rocky Linux 9 avec VMware](00-installation-ubuntu-vm/guide-installation-vmware.md)
- [Guide d'installation de Rocky Linux 9 avec VirtualBox](00-installation-ubuntu-vm/guide-installation-virtualbox.md)
- [Checklist post-installation de Rocky Linux 9](00-installation-ubuntu-vm/checklist-post-installation.md)

**Ateliers Killercoda** : aucun (la pratique se fait sur votre VM).

**Compétences acquises** :

- Créer et configurer une VM Rocky Linux 9 (2 vCPU, 4 Go, 40 Go, réseau NAT)
- Vérifier l'ISO, installer le système avec Anaconda et activer SSH (`sshd`)
- Appliquer la checklist post-installation (`dnf`, outils, utilisateur du groupe `wheel`, `firewalld`)
- Prendre et restaurer un snapshot

### [Module 01 — Linux fondamentaux](01-linux-fondamentaux/README.md)

Premiers pas sur un serveur Linux : se repérer, manipuler les fichiers, comprendre utilisateurs et permissions. Orienté **défi quotidien** (parcours en 3 jours).

**Prérequis** : Module 00 ou [Guide de l'environnement](GUIDE-ENVIRONNEMENT.md) (VM Rocky Linux 9 prête).

**Cours** :

1. [Introduction à Linux et à la console](01-linux-fondamentaux/cours/01-introduction-linux.md)
2. [Le système de fichiers Linux](01-linux-fondamentaux/cours/02-systeme-fichiers.md)
3. [Navigation et commandes de base](01-linux-fondamentaux/cours/03-navigation-commandes-base.md)
4. [Utilisateurs, groupes et permissions](01-linux-fondamentaux/cours/04-utilisateurs-permissions.md)

**Ateliers guidés** :

- [Atelier 01 — Navigation dans le système de fichiers](01-linux-fondamentaux/ateliers/atelier-01-navigation.md)
- [Atelier 02 — Gestion de fichiers, redirections et recherche](01-linux-fondamentaux/ateliers/atelier-02-gestion-fichiers.md)
- [Atelier 03 — Utilisateurs, groupes et permissions](01-linux-fondamentaux/ateliers/atelier-03-permissions.md)

**Ateliers Killercoda** (**non déclarés dans `structure.json`** (voir la section Killercoda)) :

- [Linux : naviguer et s'aider soi-même](01-linux-fondamentaux/ateliers-killercoda/atelier-01-navigation-killercoda/)
- [Linux : créer, copier, déplacer, supprimer](01-linux-fondamentaux/ateliers-killercoda/atelier-02-fichiers-killercoda/)
- [Linux : permissions, propriétaire, setgid et sticky](01-linux-fondamentaux/ateliers-killercoda/atelier-03-permissions-killercoda/)

**Parcours en jours** : [PARCOURS](01-linux-fondamentaux/PARCOURS.md) · [Checklist de compétences](01-linux-fondamentaux/CHECKLIST.md) · [Mon serveur d'entraînement](01-linux-fondamentaux/SERVEUR.md)

**Compétences acquises** :

- Naviguer et chercher dans l'arborescence sans interface graphique
- Créer, copier, déplacer et supprimer des fichiers ; utiliser redirections et pipes
- Lire et écrire des permissions (`chmod`, `chown`, setgid, sticky bit)
- Gérer utilisateurs, groupes et règles `sudo`
- Trouver de l'aide avec `man` et `--help`

### [Module 02 — Linux intermédiaire](02-linux-intermediaire/README.md)

Exploiter un serveur : surveiller les processus, piloter les services avec systemd, gérer les paquets, diagnostiquer le réseau et sécuriser SSH (parcours en 4 jours).

**Prérequis** : Module 01.

**Cours** :

1. [Processus, signaux et services systemd](02-linux-intermediaire/cours/01-processus-services.md)
2. [Gestion des paquets avec DNF](02-linux-intermediaire/cours/02-gestion-paquets.md)
3. [Réseau : les bases sous Linux](02-linux-intermediaire/cours/03-reseaux-base.md)
4. [SSH et authentification par clés](02-linux-intermediaire/cours/04-ssh-cles.md)

**Ateliers guidés** :

- [Atelier 01 — Processus et services systemd](02-linux-intermediaire/ateliers/atelier-01-processus-systemd.md)
- [Atelier 02 — Gestion des paquets avec DNF](02-linux-intermediaire/ateliers/atelier-02-apt-gestion-paquets.md)
- [Atelier 03 — Diagnostic réseau](02-linux-intermediaire/ateliers/atelier-03-diagnostic-reseau.md)
- [Atelier 04 — SSH sécurisé](02-linux-intermediaire/ateliers/atelier-04-ssh-securise.md)

**Ateliers Killercoda** (**non déclarés dans `structure.json`** (voir la section Killercoda)) :

- [Linux : processus et services systemd](02-linux-intermediaire/ateliers-killercoda/atelier-01-processus-services-killercoda/)
- [Linux : gérer les paquets avec APT](02-linux-intermediaire/ateliers-killercoda/atelier-02-apt-paquets-killercoda/)

**Parcours en jours** : [PARCOURS](02-linux-intermediaire/PARCOURS.md) · [Checklist de compétences](02-linux-intermediaire/CHECKLIST.md) · [Mon serveur d'entraînement](02-linux-intermediaire/SERVEUR.md)

**Compétences acquises** :

- Lister, prioriser et arrêter des processus ; écrire une unité systemd
- Installer, mettre à jour et auditer des paquets avec DNF et RPM
- Diagnostiquer une panne réseau couche par couche
- Se connecter par clés SSH et durcir `sshd`

### [Module 03 — Linux avancé](03-linux-avance/README.md)

Automatiser et sécuriser : scripts Bash robustes, analyse de journaux avec `grep`/`sed`/`awk`, stockage LVM et durcissement d'un serveur (parcours en 4 jours).

**Prérequis** : Modules 01 et 02.

**Cours** :

1. [Scripting Bash](03-linux-avance/cours/01-scripting-bash.md)
2. [Traitement de texte avancé : `grep`, `sed`, `awk` et expressions régulières](03-linux-avance/cours/02-traitement-texte-avance.md)
3. [Stockage Linux et LVM](03-linux-avance/cours/03-stockage-lvm.md)
4. [Sécurité et durcissement d'un serveur Linux](03-linux-avance/cours/04-securite-durcissement.md)

**Ateliers guidés** :

- [Atelier 01 — Scripts d'automatisation Bash](03-linux-avance/ateliers/atelier-01-scripts-automatisation.md)
- [Atelier 02 — `awk`, `sed` et `grep` : enquête sur des journaux](03-linux-avance/ateliers/atelier-02-awk-sed-grep.md)
- [Atelier 03 — LVM : volumes logiques, extension à chaud et snapshots](03-linux-avance/ateliers/atelier-03-lvm.md)
- [Atelier 04 — Durcissement d'un serveur Rocky Linux](03-linux-avance/ateliers/atelier-04-durcissement-serveur.md)

**Ateliers Killercoda** (**non déclarés dans `structure.json`** (voir la section Killercoda)) :

- [Linux : écrire des scripts Bash robustes](03-linux-avance/ateliers-killercoda/atelier-01-scripting-bash-killercoda/)
- [Linux : analyser du texte avec grep, awk et sed](03-linux-avance/ateliers-killercoda/atelier-02-awk-sed-grep-killercoda/)

**Parcours en jours** : [PARCOURS](03-linux-avance/PARCOURS.md) · [Checklist de compétences](03-linux-avance/CHECKLIST.md) · [Mon serveur d'entraînement](03-linux-avance/SERVEUR.md)

**Compétences acquises** :

- Écrire des scripts Bash robustes (mode strict, `getopts`, codes de retour, `trap`)
- Filtrer, compter et transformer du texte avec `grep`, `awk` et `sed`
- Créer, agrandir et sauvegarder des volumes logiques LVM
- Durcir un serveur (pare-feu, `fail2ban`, `sysctl`) et mesurer le résultat avec Lynis

### [Module 04 — Linux expert](04-linux-expert/README.md)

Comprendre Linux en profondeur : diagnostiquer la performance, construire un « conteneur » à la main (namespaces, cgroups) et centraliser les journaux (parcours en 3 jours).

**Prérequis** : Module 03.

**Cours** :

1. [Noyau Linux et performance](04-linux-expert/cours/01-noyau-performance.md)
2. [Conteneurs : namespaces et cgroups](04-linux-expert/cours/02-conteneurs-namespaces.md)
3. [Observabilité et journalisation](04-linux-expert/cours/03-observabilite-logs.md)
4. [Appels système et transitions user/kernel](04-linux-expert/cours/04-syscalls-user-kernel.md)

**Ateliers guidés** :

- [Atelier 01 — Diagnostic de performance et tuning du noyau](04-linux-expert/ateliers/atelier-01-tuning-noyau.md)
- [Atelier 02 — Construire un conteneur à la main : namespaces et cgroups](04-linux-expert/ateliers/atelier-02-namespaces-cgroups.md)
- [Atelier 03 — Journalisation centralisée avec rsyslog](04-linux-expert/ateliers/atelier-03-journalisation-centralisee.md)

**Ateliers Killercoda** (**non déclarés dans `structure.json`** (voir la section Killercoda)) :

- [Linux expert : namespaces et cgroups](04-linux-expert/ateliers-killercoda/atelier-01-namespaces-cgroups-killercoda/)

**Parcours en jours** : [PARCOURS](04-linux-expert/PARCOURS.md) · [Checklist de compétences](04-linux-expert/CHECKLIST.md) · [Mon serveur d'entraînement](04-linux-expert/SERVEUR.md)

**Compétences acquises** :

- Appliquer la méthode USE pour trouver un goulot (CPU, mémoire, disque)
- Régler le noyau avec `sysctl` et mesurer l'effet
- Isoler un processus avec les namespaces et le limiter avec les cgroups v2
- Router, centraliser et faire tourner des journaux (`rsyslog`, `logrotate`)

### [Module 05 — Outils DevOps : Git, Docker et CI/CD](05-devops-outils/README.md)

Ouverture vers les outils DevOps : versionner avec Git, empaqueter avec Docker et automatiser la livraison avec un pipeline CI/CD. Introduction avant les modules d'approfondissement 07 et 08.

**Prérequis** : Modules 00 à 02.

**Cours** :

1. [Git et workflows collaboratifs](05-devops-outils/cours/01-git-workflow.md)
2. [Docker : les fondamentaux](05-devops-outils/cours/02-docker-fondamentaux.md)
3. [Principes du CI/CD](05-devops-outils/cours/03-ci-cd-principes.md)

**Ateliers guidés** :

- [Atelier 01 — Git : commits, branches, fusions et conflits](05-devops-outils/ateliers/atelier-01-git-branches.md)
- [Atelier 02 — Votre premier Dockerfile](05-devops-outils/ateliers/atelier-02-premier-dockerfile.md)
- [Atelier 03 — Un pipeline CI/CD simple](05-devops-outils/ateliers/atelier-03-pipeline-simple.md)

**Ateliers Killercoda** : aucun (la pratique se fait sur votre VM ; voir aussi les modules 07 et 08).

**Compétences acquises** :

- Travailler avec Git : commits, branches, fusions, conflits, annulation
- Écrire et exécuter un `Dockerfile`
- Décrire un pipeline CI/CD (qualité, tests, build, déploiement, rollback)

### [Module 06 — Réseaux pour DevOps](06-reseaux-devops/README.md)

Les réseaux **orientés DevOps** : uniquement ce qu'il faut maîtriser pour déployer et dépanner des services, avec des exemples Docker et Kubernetes.

**Prérequis** : Modules 01 à 03 (le module 04 est recommandé pour les namespaces).

**Cours** :

1. [DNS : les fondamentaux pour un DevOps](06-reseaux-devops/cours/01-dns-fondamentaux.md)
2. [Ports, sockets et états TCP](06-reseaux-devops/cours/02-ports-et-sockets.md)
3. [Routage, NAT et réseaux de conteneurs](06-reseaux-devops/cours/03-routage-et-nat.md)
4. [TLS et HTTPS pour un DevOps](06-reseaux-devops/cours/04-tls-et-https.md)
5. [Diagnostic réseau pour DevOps](06-reseaux-devops/cours/05-diagnostic-reseau-devops.md)

**Ateliers guidés** :

- [Atelier 01 — Résolution DNS : dig, resolvectl, dnsmasq et TTL](06-reseaux-devops/ateliers/atelier-01-dns-resolution.md)
- [Atelier 02 — Ports, sockets et états TCP](06-reseaux-devops/ateliers/atelier-02-ports-et-services.md)
- [Atelier 03 — Routage et NAT : deux namespaces, un pont et iptables](06-reseaux-devops/ateliers/atelier-03-routage-nat.md)
- [Atelier 04 — Diagnostic complet : DNS, port et certificat](06-reseaux-devops/ateliers/atelier-04-diagnostic-complet.md)

**Ateliers Killercoda** : aucun (la pratique se fait sur votre VM).

**Compétences acquises** :

- Suivre une résolution DNS complète et expliquer les TTL
- Lire les états TCP et l'exposition d'un service (`bind`, ports)
- Reconstruire à la main le réseau d'un conteneur (namespaces, veth, pont, NAT)
- Inspecter un certificat TLS et comprendre une chaîne incomplète
- Mener un diagnostic méthodique DNS → TCP → TLS → HTTP → application

### [Module 07 — Git branching interactif](07-git-branching-interactif/README.md)

Comprendre Git comme un **graphe de commits** et des pointeurs. Cours, ateliers sur de vrais dépôts et une mini-application web animée (inspirée de Learn Git Branching).

**Prérequis** : Module 05 (bases de Git).

**Cours** :

1. [Modéliser Git : un graphe de commits](07-git-branching-interactif/cours/01-modeliser-git.md)
2. [Branches, `switch` et HEAD](07-git-branching-interactif/cours/02-branches-et-checkout.md)
3. [Merge, rebase et cherry-pick](07-git-branching-interactif/cours/03-merge-rebase-cherry-pick.md)
4. [Reflog et récupération](07-git-branching-interactif/cours/04-reflog-et-recuperation.md)
5. [Workflows d'équipe avec Git](07-git-branching-interactif/cours/05-workflows-equipe.md)

**Ateliers guidés** :

- [Atelier 01 — Premiers commits, branches et HEAD](07-git-branching-interactif/ateliers/atelier-01-premiers-commits-branches.md)
- [Atelier 02 — Merge ou rebase ? Fusionner, rebaser, résoudre un conflit](07-git-branching-interactif/ateliers/atelier-02-merge-vs-rebase.md)
- [Atelier 03 — Cherry-pick, rétroportage et tags de version](07-git-branching-interactif/ateliers/atelier-03-cherry-pick-et-tags.md)
- [Atelier 04 — Récupération : reflog, reset et revert](07-git-branching-interactif/ateliers/atelier-04-recuperation-reflog.md)

**Exercices interactifs animés** (à ouvrir dans un navigateur : [sommaire](07-git-branching-interactif/interactif/index.html)) :

- [1. Branches de base : créer, se déplacer, committer](07-git-branching-interactif/interactif/exercices/01-branches-de-base.html)
- [2. Merge : fusionner deux historiques](07-git-branching-interactif/interactif/exercices/02-merge.html)
- [3. Rebase : rejouer ses commits sur une nouvelle base](07-git-branching-interactif/interactif/exercices/03-rebase.html)
- [4. Cherry-pick : prélever des commits précis](07-git-branching-interactif/interactif/exercices/04-cherry-pick.html)

**Ateliers Killercoda** : aucun (la pratique se fait sur votre VM).

**Compétences acquises** :

- Représenter un dépôt comme un graphe et prédire l'effet d'une commande
- Choisir entre `merge`, `rebase` et `cherry-pick`
- Récupérer du travail perdu avec le reflog ; annuler avec `revert`
- Choisir un workflow d'équipe (GitHub Flow, Git Flow, trunk-based) et utiliser Conventional Commits

### [Module 08 — Docker approfondi](08-docker-approfondi/README.md)

De l'usage à la maîtrise de Docker : comment ça fonctionne, comment construire des images de production, comment orchestrer plusieurs conteneurs et les sécuriser.

**Prérequis** : Modules 04 (namespaces, cgroups), 06 (réseaux) et 05 (bases de Docker).

**Cours** :

1. [Architecture de Docker](08-docker-approfondi/cours/01-architecture-docker.md)
2. [Images et couches](08-docker-approfondi/cours/02-images-et-couches.md)
3. [Dockerfile avancé](08-docker-approfondi/cours/03-dockerfile-avance.md)
4. [Réseau et stockage dans Docker](08-docker-approfondi/cours/04-reseau-et-stockage-docker.md)
5. [Docker Compose](08-docker-approfondi/cours/05-docker-compose.md)
6. [Sécurité des conteneurs et bonnes pratiques](08-docker-approfondi/cours/06-securite-et-bonnes-pratiques.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [Docker : premiers pas, conteneurs éphémères et volumes](08-docker-approfondi/ateliers-killercoda/atelier-01-premiers-pas/)
- [Dockerfile : de l'image naïve au multi-stage](08-docker-approfondi/ateliers-killercoda/atelier-02-dockerfile-multistage/)
- [Docker Compose : réseau personnalisé et DNS interne](08-docker-approfondi/ateliers-killercoda/atelier-03-compose-reseau/)

**Compétences acquises** :

- Expliquer la chaîne `docker` → `dockerd` → `containerd` → `runc`
- Écrire un Dockerfile de production (multi-stage, cache, BuildKit, non-root, PID 1)
- Concevoir réseau et stockage Docker (DNS interne, DNAT, volumes, sauvegarde)
- Orchestrer une pile avec Compose (healthchecks, profils, surcharges)
- Durcir un conteneur (capabilities, seccomp, lecture seule, secrets, scan)

### [Module 09 — Kubernetes approfondi](09-kubernetes-approfondi/README.md)

Kubernetes de niveau CKA/CKAD : comprendre l'architecture, déployer et exposer des applications, gérer stockage et configuration, ordonnancer et sécuriser.

**Prérequis** : Modules 04, 06 et 08.

**Cours** :

1. [Kubernetes : architecture et composants](09-kubernetes-approfondi/cours/01-architecture-et-composants.md)
2. [Pods et workloads](09-kubernetes-approfondi/cours/02-pods-et-workloads.md)
3. [Services et réseau dans Kubernetes](09-kubernetes-approfondi/cours/03-services-et-reseau-kubernetes.md)
4. [Stockage et persistance dans Kubernetes](09-kubernetes-approfondi/cours/04-stockage-persistance.md)
5. [Configuration et secrets](09-kubernetes-approfondi/cours/05-configuration-et-secrets.md)
6. [Scheduling et gestion des ressources](09-kubernetes-approfondi/cours/06-scheduling-et-ressources.md)
7. [Sécurité : RBAC, Pod Security et NetworkPolicies](09-kubernetes-approfondi/cours/07-securite-rbac-et-networkpolicies.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [Kubernetes : premier Pod, Deployment, rollout et rollback](09-kubernetes-approfondi/ateliers-killercoda/atelier-01-premier-pod-et-deployment/)
- [Kubernetes : Service ClusterIP et NodePort](09-kubernetes-approfondi/ateliers-killercoda/atelier-02-service-et-nodeport/)
- [Kubernetes : ConfigMap, Secret et RBAC](09-kubernetes-approfondi/ateliers-killercoda/atelier-03-configmap-secret-et-rbac/)

**Compétences acquises** :

- Expliquer le flux d'un `kubectl apply` et le rôle de chaque composant
- Choisir le bon workload (Deployment, StatefulSet, DaemonSet, Job) et gérer un rollout
- Exposer et relier des applications (Services, CoreDNS, Ingress, NetworkPolicies)
- Gérer stockage persistant, ConfigMaps et Secrets
- Contrôler le placement (requests/limits, taints, affinités) et sécuriser (RBAC, Pod Security)

### [Module 12 — CI/CD complet](12-cicd/README.md)

La chaîne de **livraison continue** : écrire des pipelines as code, produire des artefacts versionnés et signés, automatiser les tests et la sécurité, déployer progressivement et adopter GitOps. Le dossier porte le numéro 12, mais **ce module se lit après Kubernetes (09) et avant Monitoring (10)**.

**Prérequis** : Modules 07 (Git), 08 (Docker) et 09 (Kubernetes).

**Cours** :

1. [Introduction au CI/CD](12-cicd/cours/01-introduction-cicd.md)
2. [Pipeline as code avec GitHub Actions](12-cicd/cours/02-pipeline-as-code-github-actions.md)
3. [GitLab CI et alternatives](12-cicd/cours/03-gitlab-ci-et-alternatives.md)
4. [Build, artefacts et registries](12-cicd/cours/04-build-artefacts-et-registries.md)
5. [Tests automatisés dans la pipeline](12-cicd/cours/05-tests-automatises-dans-la-pipeline.md)
6. [Sécurité dans la CI](12-cicd/cours/06-securite-dans-la-ci.md)
7. [Stratégies de déploiement](12-cicd/cours/07-strategies-de-deploiement.md)
8. [GitOps et déploiement déclaratif](12-cicd/cours/08-gitops-et-deploiement-declaratif.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [CI/CD : votre premier workflow GitHub Actions avec act](12-cicd/ateliers-killercoda/atelier-01-premier-workflow-actions/)
- [CI/CD : pipeline build, test et push vers un registry](12-cicd/ateliers-killercoda/atelier-02-pipeline-build-test-push/)
- [CI/CD : sécurité, scan Trivy et SBOM CycloneDX](12-cicd/ateliers-killercoda/atelier-03-securite-sast-sbom/)
- [CI/CD : déploiement canary sur Kubernetes](12-cicd/ateliers-killercoda/atelier-04-deploiement-canary-kubernetes/)

**Compétences acquises** :

- Écrire une pipeline as code (GitHub Actions, GitLab CI) et la tester en local avec `act`
- Construire, versionner, signer et publier des artefacts dans un registre
- Organiser les tests et sécuriser la CI (SAST, SCA, secrets, SBOM, provenance)
- Déployer en rolling, blue/green ou canary avec un retour arrière prêt
- Mettre en place GitOps avec Argo CD et un dépôt de configuration séparé

### [Module 13 — Infrastructure as Code (Terraform et Ansible)](13-iac/README.md)

L'**Infrastructure as Code** : décrire l'infrastructure dans des fichiers versionnés, la **provisionner** avec Terraform / OpenTofu et la **configurer** avec Ansible. Le dossier porte le numéro 13, mais **ce module se lit juste après le CI/CD (12)** et avant Monitoring (10).

**Prérequis** : Modules 04 (Linux), 06 (Réseaux), 07 (Git) et 12 (CI/CD) ; des notions de cloud aident mais ne sont pas nécessaires.

**Cours** :

1. [Introduction à l'Infrastructure as Code](13-iac/cours/01-introduction-iac.md)
2. [Terraform : les fondamentaux](13-iac/cours/02-terraform-fondamentaux.md)
3. [Terraform avancé](13-iac/cours/03-terraform-avance.md)
4. [Ansible : les fondamentaux](13-iac/cours/04-ansible-fondamentaux.md)
5. [Ansible avancé](13-iac/cours/05-ansible-avance.md)
6. [Terraform ou Ansible ?](13-iac/cours/06-terraform-vs-ansible.md)
7. [Bonnes pratiques IaC](13-iac/cours/07-bonnes-pratiques-iac.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [IaC : premier projet Terraform (provider local)](13-iac/ateliers-killercoda/atelier-01-premier-projet-terraform/)
- [IaC : playbook Ansible idempotent (nginx)](13-iac/ateliers-killercoda/atelier-02-ansible-playbook-idempotent/)
- [IaC : rôle Ansible et modularité](13-iac/ateliers-killercoda/atelier-03-modules-et-roles/)

**Compétences acquises** :

- Expliquer l'IaC, la dérive et l'idempotence, et choisir déclaratif ou impératif
- Écrire un projet Terraform (providers, variables, state, modules) et lire ses plans
- Écrire des playbooks et des rôles Ansible idempotents (templates, handlers, Vault)
- Choisir Terraform, Ansible ou Packer selon le besoin et les combiner
- Bâtir un pipeline IaC (plan en PR, apply au merge, détection de dérive) avec tests

### [Module 14 — Cloud AWS](14-cloud-aws/README.md)

Les **fondamentaux du cloud AWS** : modèle IaaS/PaaS/SaaS, sécurité avec IAM, calcul (EC2, EKS, ECS, Lambda), réseau VPC, stockage (S3, EBS, EFS) et maîtrise des coûts. Le dossier porte le numéro 14, mais **ce module se lit après l'IaC (13)** et avant Monitoring (10) : on provisionne l'infrastructure cloud, on la déploie, on l'observe. Les ateliers Killercoda utilisent **LocalStack** (émulateur, pas AWS réel).

**Prérequis** : Modules 04 (Linux), 06 (Réseaux), 08 (Docker) et 13 (IaC) ; le module 09 (Kubernetes) aide pour EKS.

**Cours** :

1. [Fondamentaux du cloud](14-cloud-aws/cours/01-fondamentaux-cloud.md)
2. [AWS IAM et sécurité](14-cloud-aws/cours/02-aws-iam-et-securite.md)
3. [AWS : le calcul (EC2, EKS, ECS, Lambda)](14-cloud-aws/cours/03-aws-compute-ec2-et-eks.md)
4. [AWS : le réseau (VPC)](14-cloud-aws/cours/04-aws-reseau-vpc.md)
5. [AWS : le stockage (S3, EBS, EFS)](14-cloud-aws/cours/05-aws-stockage-s3-ebs-efs.md)
6. [AWS : coûts et introduction au FinOps](14-cloud-aws/cours/06-aws-couts-finops-intro.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [AWS : LocalStack, premiers pas avec awscli et S3](14-cloud-aws/ateliers-killercoda/atelier-01-localstack-premiers-pas/)
- [AWS : S3 avec awscli, versioning, restauration et cycle de vie](14-cloud-aws/ateliers-killercoda/atelier-02-s3-avec-awscli/)
- [AWS : utilisateur IAM, policy de moindre privilège et correction](14-cloud-aws/ateliers-killercoda/atelier-03-iam-policies/)

**Compétences acquises** :

- Situer IaaS, PaaS et SaaS, et expliquer régions, zones de disponibilité et responsabilité partagée
- Écrire une policy IAM de moindre privilège et utiliser des rôles plutôt que des clés
- Choisir entre EC2, ECS, EKS, Fargate et Lambda selon le besoin
- Concevoir un VPC trois tiers (public, privé, isolé) et distinguer security group et NACL
- Choisir S3, EBS ou EFS, activer versioning et cycle de vie, puis estimer et réduire une facture

### [Module 15 — GitOps avec Argo CD (approfondissement)](15-gitops-argocd/README.md)

L'**approfondissement GitOps** : principes OpenGitOps, architecture d'Argo CD, politiques de synchronisation (`selfHeal`, `prune`, vagues, hooks), ApplicationSets multi-environnements, Kustomize et Helm, gestion des secrets et Flux CD. Le dossier porte le numéro 15, mais **ce module se lit après le Cloud AWS (14)** et avant Monitoring (10) : on provisionne, on déploie en continu par GitOps, on observe. Les ateliers Killercoda utilisent un cluster Kubernetes d'un nœud.

**Prérequis** : Modules 09 (Kubernetes), 12 (CI/CD) et 13 (IaC) ; le module 14 (Cloud AWS) est un plus.

**Cours** :

1. [Principes GitOps avancés](15-gitops-argocd/cours/01-principes-gitops-avances.md)
2. [Argo CD : architecture](15-gitops-argocd/cours/02-argo-cd-architecture.md)
3. [Application et politiques de synchronisation](15-gitops-argocd/cours/03-application-et-sync-policies.md)
4. [ApplicationSets et multi-environnements](15-gitops-argocd/cours/04-applicationsets-multi-env.md)
5. [Kustomize et Helm avec Argo CD](15-gitops-argocd/cours/05-kustomize-et-helm-avec-argo.md)
6. [Secrets dans GitOps](15-gitops-argocd/cours/06-secrets-dans-gitops.md)
7. [Flux CD et alternatives](15-gitops-argocd/cours/07-flux-cd-et-alternatives.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [Argo CD : installation et premier déploiement](15-gitops-argocd/ateliers-killercoda/atelier-01-argo-cd-installation-premier-deploiement/)
- [Argo CD : self-heal et prune](15-gitops-argocd/ateliers-killercoda/atelier-02-selfheal-et-prune/)
- [Argo CD : ApplicationSet multi-environnements](15-gitops-argocd/ateliers-killercoda/atelier-03-applicationset-multi-env/)

**Compétences acquises** :

- Énoncer les quatre principes OpenGitOps et situer une organisation sur l'échelle de maturité
- Installer et sécuriser Argo CD (projets, RBAC, SSO, notifications)
- Régler une politique de synchronisation (automated, prune, selfHeal, vagues, hooks)
- Générer des applications multi-environnements avec un ApplicationSet
- Structurer un dépôt avec Kustomize et Helm, gérer les secrets sans les commiter, comparer Argo CD et Flux

### [Module 16 — DevSecOps (supply chain, signature, policy as code)](16-devsecops/README.md)

Le **DevSecOps** approfondi : sécurité de toute la chaîne d'approvisionnement logicielle (SLSA, SBOM, SCA), signature et provenance des artefacts (cosign, Sigstore), politiques d'admission Kubernetes (Kyverno, Gatekeeper, ValidatingAdmissionPolicy), gestion des secrets (Vault, secrets dynamiques) et durcissement (CIS, Pod Security Standards). Le dossier porte le numéro 16, mais **ce module se lit après le GitOps (15)** et avant Monitoring (10) : on déploie en continu, on sécurise ce qui est déployé, on observe.

**Prérequis** : Modules 08 (Docker), 09 (Kubernetes), 12 (CI/CD) et 15 (GitOps).

**Cours** :

1. [Introduction au DevSecOps](16-devsecops/cours/01-introduction-devsecops.md)
2. [Sécurité de la chaîne d'approvisionnement logicielle](16-devsecops/cours/02-supply-chain-security.md)
3. [Signature et provenance](16-devsecops/cours/03-signature-et-provenance.md)
4. [Policy as code pour Kubernetes](16-devsecops/cours/04-policy-as-code-kubernetes.md)
5. [Gestion des secrets](16-devsecops/cours/05-secrets-management.md)
6. [Durcissement et CIS Benchmarks](16-devsecops/cours/06-hardening-et-cis-benchmarks.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [DevSecOps : SBOM et scan de vulnérabilités](16-devsecops/ateliers-killercoda/atelier-01-sbom-et-scan-vulnerabilites/)
- [DevSecOps : signature d'image avec cosign](16-devsecops/ateliers-killercoda/atelier-02-signature-image-cosign/)
- [DevSecOps : politiques Kyverno (interdire :latest)](16-devsecops/ateliers-killercoda/atelier-03-kyverno-policies/)

**Compétences acquises** :

- Décrire un pipeline sécurisé et situer les contrôles dans les quatre piliers (code, build, deploy, runtime)
- Produire une SBOM, scanner avec Trivy et prioriser les vulnérabilités
- Signer une image avec cosign, vérifier signature et provenance, comprendre keyless et attestations
- Écrire, tester et déployer des politiques d'admission (Audit puis Enforce)
- Choisir une stratégie de secrets (Vault, gestionnaires cloud) et durcir nœuds, cluster et pods

### [Module 17 — Platform Engineering (IDP, Backstage, Crossplane)](17-platform-engineering/README.md)

Le **Platform Engineering** pour DevOps confirmés : plateforme interne comme produit, composants d'une IDP, portail et catalogue avec Backstage, plan de contrôle d'infrastructure avec Crossplane, golden paths et garde-fous, Team Topologies et expérience développeur. **Module senior, facultatif** : le dossier porte le numéro 17, mais il se lit **après le DevSecOps (16)** et avant Monitoring (10).

**Prérequis** : Modules 09 (Kubernetes), 12 (CI/CD), 15 (GitOps) et 16 (DevSecOps) ; 13 (IaC) recommandé. Module senior, facultatif.

**Cours** :

1. [Introduction au Platform Engineering](17-platform-engineering/cours/01-introduction-platform-engineering.md)
2. [La plateforme interne de développement (IDP)](17-platform-engineering/cours/02-internal-developer-platform.md)
3. [Backstage, le portail développeur](17-platform-engineering/cours/03-backstage-portal.md)
4. [Crossplane, le plan de contrôle d'infrastructure](17-platform-engineering/cours/04-crossplane-control-plane.md)
5. [Golden paths et modèles de services](17-platform-engineering/cours/05-golden-paths-et-templates.md)
6. [Team Topologies, culture et expérience développeur](17-platform-engineering/cours/06-team-topologies-et-culture.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [Platform Engineering : catalogue Backstage](17-platform-engineering/ateliers-killercoda/atelier-01-backstage-catalogue/)
- [Platform Engineering : premier composite Crossplane](17-platform-engineering/ateliers-killercoda/atelier-02-crossplane-premier-composite/)

**Compétences acquises** :

- Expliquer le Platform Engineering et défendre une plateforme comme produit avec des métriques
- Décrire les composants d'une IDP et éviter les anti-patterns (plateforme goulot)
- Décrire des services dans un catalogue Backstage (entités, relations)
- Définir une API de plateforme avec Crossplane (XRD, Composition) et la comparer à Terraform
- Concevoir un golden path avec garde-fous et organiser les équipes avec Team Topologies

### [Module 18 — FinOps (OpenCost, rightsizing, gouvernance)](18-finops/README.md)

Le **FinOps** pour DevOps et Platform Engineers : principes et cycle Inform / Optimize / Operate, étiquetage et showback, OpenCost et Kubecost pour Kubernetes, rightsizing, autoscaling, Spot et engagements, gouvernance, culture et KPI (coût par transaction). **Module senior, facultatif** : le dossier porte le numéro 18, mais il se lit **après la plateforme (17)** et avant Monitoring (10).

**Prérequis** : Modules 09 (Kubernetes) et 14 (Cloud AWS) ; 10 (Monitoring) recommandé (les ateliers installent Prometheus). Module senior, facultatif.

**Cours** :

1. [Introduction au FinOps](18-finops/cours/01-introduction-finops.md)
2. [Étiquetage, allocation des coûts et showback](18-finops/cours/02-tagging-et-showback.md)
3. [OpenCost et Kubecost : le coût dans Kubernetes](18-finops/cours/03-kubecost-opencost.md)
4. [Rightsizing et optimisation des coûts](18-finops/cours/04-rightsizing-et-optimisation.md)
5. [Culture FinOps et gouvernance](18-finops/cours/05-culture-finops-et-gouvernance.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [FinOps : installer OpenCost et lire les coûts](18-finops/ateliers-killercoda/atelier-01-opencost-installation/)
- [FinOps : rightsizing des requests avec OpenCost](18-finops/ateliers-killercoda/atelier-02-rightsizing-requests/)

**Compétences acquises** :

- Expliquer le FinOps, ses phases et l'économie unitaire
- Définir une stratégie d'étiquetage et mettre en place un showback
- Installer OpenCost et lire l'allocation, l'efficience et le coût inactif dans Kubernetes
- Rightsizer des requests et choisir HPA, VPA, Karpenter, Spot et engagements dans le bon ordre
- Instaurer budgets, alertes, gouvernance et KPI de coût

### [Module 10 — Monitoring & Observabilité](10-monitoring-observabilite/README.md)

Observer, mesurer et alerter sur un système en production, avec les trois piliers : **métriques**, **logs** et **traces**.

**Prérequis** : Modules 04, 06, 08 et 09 ; les modules 12 (CI/CD), 13 (IaC), 14 (Cloud AWS), 15 (GitOps Argo CD) et 16 (DevSecOps) sont recommandés avant (les modules 17 et 18, seniors, sont facultatifs).

**Cours** :

1. [Introduction à l'observabilité](10-monitoring-observabilite/cours/01-introduction-observabilite.md)
2. [Prometheus : fondamentaux](10-monitoring-observabilite/cours/02-prometheus-fondamentaux.md)
3. [PromQL et types de métriques](10-monitoring-observabilite/cours/03-promql-et-metriques.md)
4. [Grafana : visualisation](10-monitoring-observabilite/cours/04-grafana-visualisation.md)
5. [Alertmanager et stratégie d'alerte](10-monitoring-observabilite/cours/05-alertmanager-alertes.md)
6. [Logs avec Loki](10-monitoring-observabilite/cours/06-logs-avec-loki.md)
7. [Traces distribuées et OpenTelemetry](10-monitoring-observabilite/cours/07-traces-et-opentelemetry.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [Prometheus et Grafana : votre première pile de monitoring](10-monitoring-observabilite/ateliers-killercoda/atelier-01-prometheus-grafana-ubuntu/)
- [PromQL : interroger Prometheus](10-monitoring-observabilite/ateliers-killercoda/atelier-02-promql-requetes/)
- [Alertes : règles Prometheus et Alertmanager](10-monitoring-observabilite/ateliers-killercoda/atelier-03-alertes-avec-alertmanager/)
- [Monitoring Kubernetes avec kube-prometheus-stack](10-monitoring-observabilite/ateliers-killercoda/atelier-04-monitoring-kubernetes/)

**Compétences acquises** :

- Choisir quoi mesurer (signaux d'or, RED, USE) et exprimer des SLO
- Déployer Prometheus et Grafana et écrire des requêtes PromQL justes
- Concevoir des alertes utiles et configurer Alertmanager
- Centraliser des logs avec Loki et comprendre traces et OpenTelemetry
- Monitorer un cluster Kubernetes avec `kube-prometheus-stack`

### [Module 11 — SRE : pratiques d'ingénierie de fiabilité](11-sre-pratiques/README.md)

Des **pratiques** d'ingénierie de fiabilité (et non des outils) : prépare aux rôles de SRE, Platform Engineer ou DevOps senior. *Ce module se vit plus qu'il ne s'apprend.*

**Prérequis** : Modules 01 à 10 et 12 à 16, surtout le module 10 (observabilité).

**Cours** :

1. [Introduction au SRE (Site Reliability Engineering)](11-sre-pratiques/cours/01-introduction-sre.md)
2. [SLI, SLO et budget d'erreur](11-sre-pratiques/cours/02-slo-sli-error-budget.md)
3. [Gestion d'incident et astreinte (on-call)](11-sre-pratiques/cours/03-gestion-incident-et-oncall.md)
4. [Postmortem blameless](11-sre-pratiques/cours/04-postmortem-blameless.md)
5. [Runbooks, toil et automatisation](11-sre-pratiques/cours/05-runbooks-et-automatisation.md)
6. [Chaos engineering](11-sre-pratiques/cours/06-chaos-engineering.md)
7. [Patterns de fiabilité](11-sre-pratiques/cours/07-patterns-fiabilite.md)

**Ateliers Killercoda** (déclarés dans `structure.json`) :

- [SRE : définir un SLO et calculer le budget d'erreur](11-sre-pratiques/ateliers-killercoda/atelier-01-definir-slo-et-error-budget/)
- [SRE : rédiger un postmortem blameless](11-sre-pratiques/ateliers-killercoda/atelier-02-postmortem-blameless/)
- [SRE : chaos engineering basique sur Kubernetes](11-sre-pratiques/ateliers-killercoda/atelier-03-chaos-engineering-basique/)

**Compétences acquises** :

- Définir des SLI/SLO, calculer le budget d'erreur et écrire une politique de release
- Organiser la réponse à un incident et une astreinte soutenable
- Rédiger un postmortem blameless qui produit des actions suivies
- Écrire des runbooks, mesurer et réduire le toil
- Mener une expérience de chaos et concevoir pour la panne (timeouts, retries, circuit breakers)

## 🧪 Ateliers Killercoda

**[Killercoda](https://killercoda.com/)** ouvre dans le navigateur un vrai serveur Linux ou un vrai cluster Kubernetes, prêt en quelques secondes. Chaque étape de nos scénarios est **vérifiée automatiquement** (bouton *Vérifier*).

- **Publier et lancer les scénarios** : procédure d'import (lien du dépôt au profil, mises à jour, tests) dans [**KILLERCODA.md**](KILLERCODA.md) ; liste des scénarios déclarés dans [`structure.json`](structure.json).
- **Backends utilisés** : `ubuntu` (machine Ubuntu avec Docker préinstallé) et `kubernetes-kubeadm-1node` (cluster Kubernetes à un nœud, `kubectl` prêt).
- **Modules couverts et déclarés** : 08 (Docker), 09 (Kubernetes), 12 (CI/CD), 13 (IaC), 14 (Cloud AWS, avec LocalStack), 15 (GitOps Argo CD), 16 (DevSecOps), 17 (Platform Engineering, senior), 18 (FinOps, senior), 10 (Monitoring) et 11 (SRE) — **33 scénarios** déclarés dans `structure.json`.
- **Modules Linux (01 à 04)** : **8 scénarios Killercoda** existent (dossiers `*/ateliers-killercoda/`) mais ne sont **pas encore déclarés** dans `structure.json` : tant qu'ils n'y figurent pas, Killercoda les ignore. Les ajouter est une décision à prendre (voir [KILLERCODA.md, section 5](KILLERCODA.md#5-et-les-scénarios-linux-01-à-04-)). En attendant, leurs ateliers guidés se pratiquent sur votre VM.

- **Module 12 (CI/CD)** : il utilise `act` pour exécuter GitHub Actions localement, car Killercoda ne peut pas déclencher de vrais workflows GitHub.

> ⚠️ **Attention** : la détection par Killercoda de scénarios rangés sous `<module>/ateliers-killercoda/` n'a pas encore été confirmée sur la plateforme ; une variante de secours (groupes) et une option « dépôts séparés » sont documentées dans [KILLERCODA.md](KILLERCODA.md).

## 🛠️ Environnement de travail

> 📘 L'environnement de référence (VM, snapshots, dépannage, migration) est décrit en détail dans le [**Guide de l'environnement**](GUIDE-ENVIRONNEMENT.md), avec sa [cheatsheet](environnement/CHEATSHEET.md) et ses [scénarios](environnement/SCENARIOS.md). Le tableau ci-dessous en rappelle les prérequis matériels.

Tout le cursus Linux (modules 01 à 04) se pratique sur une **VM Rocky Linux 9** (que vous construisez avec Vagrant, voir [GUIDE-ENVIRONNEMENT.md](GUIDE-ENVIRONNEMENT.md)). Si vous devez la recréer manuellement, la procédure est au [module 00](00-installation-ubuntu-vm/README.md).

| Élément | Minimum | Recommandé |
|---|---|---|
| RAM de la machine hôte | 8 Go | 16 Go |
| Espace disque libre | 60 Go | 100 Go (SSD) |
| Processeur | 4 cœurs, virtualisation (VT-x / AMD-V) activée | 8 cœurs |
| Virtualisation | VirtualBox 7.x **ou** VMware Workstation/Fusion | — |
| Connexion Internet | Oui | — |

- **Installer** : le plus simple est Vagrant (voir le [Guide de l'environnement](GUIDE-ENVIRONNEMENT.md)) ; pour une installation manuelle, guides [VMware](00-installation-ubuntu-vm/guide-installation-vmware.md) ou [VirtualBox](00-installation-ubuntu-vm/guide-installation-virtualbox.md), puis la [checklist post-installation](00-installation-ubuntu-vm/checklist-post-installation.md).
- **Se connecter** : en **SSH** depuis votre machine hôte (`vagrant ssh` dans `environnement/vagrant`, ou `ssh` avec les paramètres de `vagrant ssh-config`) plutôt que depuis la fenêtre de la VM. Procédure détaillée dans [`SERVEUR.md`](01-linux-fondamentaux/SERVEUR.md).
- **Snapshots** : un snapshot `00-installation-propre`, puis un snapshot avant chaque jour ou atelier (`jour-XX-avant`). Pour revenir en arrière, restaurez-le.
- **Killercoda en complément** : pour s'échauffer ou réviser sans VM, ou quand une machine plus puissante est nécessaire (Kubernetes, pile de monitoring). Les modules 08 à 18 s'appuient sur Killercoda ; sur votre VM Rocky, les commandes équivalentes fonctionnent (Podman est installé ; pour Docker : [module 05](05-devops-outils/cours/02-docker-fondamentaux.md)).
- **Ressources matérielles** : la pile de monitoring (module 10) et Kubernetes demandent plus de mémoire : arrêtez les conteneurs d'un atelier avant de lancer le suivant.

### Variantes de la box

Ce cours utilise la box publique `rockylinux/9`. Selon la version de la box et l'hyperviseur, tu peux observer des différences mineures :

- **Système de fichiers** : XFS (par défaut sur Rocky) ou ext4.
- **Disposition disque** : `sda1/sda2/sda3` ou LVM (`/dev/mapper/rocky-root`).
- **Interfaces réseau** : `eth0`, `enp0s3` ou `ens33`.

Ce sont des variantes normales. Les cours expliquent comment les **identifier** (avec `lsblk -f`, `ip -br a`, `df -T`) pour que tu puisses adapter les commandes. Note les valeurs réelles de ton environnement dans ton journal de bord (`environnement/journaux/<pseudo>.md`).

## 📚 Ressources transverses

| Ressource | Contenu |
|---|---|
| [`CARNET-DE-BORD.md`](CARNET-DE-BORD.md) | Historique des problèmes rencontrés dans le dépôt et des correctifs appliqués |
| [`GUIDE-ENVIRONNEMENT.md`](GUIDE-ENVIRONNEMENT.md) | Guide compagnon de l'environnement : installation, usage quotidien, snapshots, dépannage, migration, FAQ |
| [`environnement/CHEATSHEET.md`](environnement/CHEATSHEET.md) · [`environnement/SCENARIOS.md`](environnement/SCENARIOS.md) | Cheatsheet imprimable · scénarios concrets |
| [`ressources/cheatsheets/commandes-linux.md`](ressources/cheatsheets/commandes-linux.md) | Aide-mémoire des commandes Linux |
| [`ressources/cheatsheets/vim.md`](ressources/cheatsheets/vim.md) | Aide-mémoire Vim |
| [`ressources/cheatsheets/bash-scripting.md`](ressources/cheatsheets/bash-scripting.md) | Aide-mémoire scripting Bash |
| [`ressources/liens-utiles.md`](ressources/liens-utiles.md) | Documentation officielle, man pages, ressources DevOps |
| [`KILLERCODA.md`](KILLERCODA.md) | Publier et tester les scénarios Killercoda (options A et B) |
| [`structure.json`](structure.json) | Déclaration des scénarios Killercoda (monorepo) |
| [`RESTRUCTURATION-LUC.md`](RESTRUCTURATION-LUC.md) | Cursus Linux orienté *Linux Upskill Challenge* (14 jours, défis, checklists) |
| [`scripts/check-killercoda.py`](scripts/check-killercoda.py) · [`scripts/export-killercoda-repos.sh`](scripts/export-killercoda-repos.sh) | Contrôle local des scénarios · export en dépôts séparés |

## 🤝 Contribution

Les contributions (corrections, clarifications, nouveaux exercices) sont les bienvenues :

1. Ouvrez une *issue* pour décrire le problème ou la proposition.
2. Créez une branche : `git switch -c correction/mon-sujet`.
3. Respectez le style : français, ton pédagogique, blocs de code avec langage, encadrés `💡 / ⚠️ / 📌`, titres de cours et d'ateliers cohérents avec le catalogue.
4. Testez les commandes sur **Rocky Linux 9** pour les modules 01 à 04 (et sur Killercoda pour les scénarios : `python3 scripts/check-killercoda.py` avant de pousser).
5. Ouvrez une *pull request* avec une description claire (Conventional Commits recommandés : `feat:`, `fix:`, `docs:`).

## 📜 Licence

Le contenu pédagogique est publié sous licence **[CC BY-SA 4.0](LICENSE)** : vous pouvez le partager et l'adapter, à condition de citer Worketyamo et de conserver la même licence. Les extraits de code sont fournis à titre pédagogique, « tels quels », sans garantie.

## 📈 Chiffres clés

| | |
|---|---|
| Modules | **19** (00 à 18) |
| Cours | **101** |
| Ateliers guidés (fichiers `ateliers/`) | **25** |
| Exercices interactifs animés (module 07) | **4** |
| Scénarios Killercoda | **41** (33 déclarés dans `structure.json`, 8 à déclarer) |
| Lignes de contenu (approximatif) | **≈ 50 600** |

