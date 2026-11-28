# 🎯 Parcours recommandés

Le cursus compte 19 modules (00 à 18). Selon votre objectif professionnel, vous n'avez pas besoin de tout suivre. Cette page propose **5 parcours** construits à partir de la [matrice des prérequis](./PREREQUISITES.md).

> ⚠️ **Les numéros de dossiers ne suivent pas l'ordre pédagogique** : les modules 12 à 18 se lisent avant 10 et 11 dans le parcours complet. Chaque parcours ci-dessous donne l'ordre à suivre.
>
> ⏱️ **Les durées sont indicatives** (somme des durées de la matrice, non mesurées sur des apprenants). Prévoyez 30 à 50 % de plus si vous découvrez les outils.

| Parcours | Objectif | Durée |
|---|---|---|
| [A. DevOps Junior (socle)](#parcours-a) | Administrer Linux, conteneuriser, orchestrer, livrer | ≈ 61 h |
| [B. SRE / Fiabilité](#parcours-b) | Observer, définir des SLO, gérer les incidents | ≈ 104 h |
| [C. Cloud / Platform Engineer](#parcours-c) | Provisionner le cloud et construire une plateforme interne | ≈ 100 h |
| [D. DevSecOps](#parcours-d) | Sécuriser la chaîne de livraison | ≈ 86 h |
| [E. Complet](#parcours-e) | L'intégralité du cursus | ≈ 126 h |

**Rappel** : les modules 15, 16 et 17 ont des prérequis en chaîne (16 exige 15, qui exige 13 ; 17 exige 16). Les parcours B et C incluent donc des modules que vous n'aviez peut-être pas prévus : ils sont signalés.

---

<a id="parcours-a"></a>

## Parcours A : DevOps Junior (socle)

**Objectif professionnel** : tenir un premier poste DevOps ou administrateur système : gérer des serveurs Linux, construire et déployer des conteneurs, livrer via un pipeline CI/CD.

**Durée totale estimée** : ≈ 61 h.

```mermaid
flowchart LR
    M00["00 Installation"] --> M01["01 Linux fond."] --> M02["02 Linux interm."] --> M03["03 Linux avancé"] --> M04["04 Linux expert"]
    M04 --> M06["06 Réseaux"] --> M07["07 Git"] --> M08["08 Docker"] --> M09["09 Kubernetes"] --> M12["12 CI/CD"]
```

**Séquence** :

1. [00 Installation](./00-installation-ubuntu-vm/README.md)
2. [01 Linux fondamentaux](./01-linux-fondamentaux/README.md)
3. [02 Linux intermédiaire](./02-linux-intermediaire/README.md)
4. [03 Linux avancé](./03-linux-avance/README.md)
5. [04 Linux expert](./04-linux-expert/README.md)
6. [06 Réseaux DevOps](./06-reseaux-devops/README.md)
7. [07 Git branching interactif](./07-git-branching-interactif/README.md)
8. [08 Docker approfondi](./08-docker-approfondi/README.md)
9. [09 Kubernetes approfondi](./09-kubernetes-approfondi/README.md)
10. [12 CI/CD](./12-cicd/README.md)

> 💡 Le module [05 Outils DevOps](./05-devops-outils/README.md) n'est pas dans cette séquence : il est **recommandé** avant 07, 08 et 12, mais optionnel si vous connaissez déjà Git, Docker et les bases du CI/CD.

**Compétences à la sortie** :
- Administrer un serveur Rocky Linux en SSH : processus, services, paquets, stockage LVM, durcissement, scripts Bash.
- Expliquer un conteneur au niveau du noyau (namespaces, cgroups) et diagnostiquer une panne DNS, TCP ou TLS.
- Travailler en équipe avec Git (rebase, cherry-pick, reflog).
- Construire, durcir et orchestrer des conteneurs (Docker, Kubernetes).
- Écrire un pipeline CI/CD, publier des artefacts et appliquer une stratégie de déploiement progressif.

**Ce que ce parcours ne couvre pas** :
- Infrastructure as Code (Terraform, Ansible) et cloud public.
- Observabilité (Prometheus, Grafana, Loki) et pratiques SRE (SLO, postmortems).
- GitOps en profondeur, sécurité de la chaîne d'approvisionnement, plateformes internes, FinOps.
- Un poste en production demande aussi ces briques ; ce parcours donne le socle, pas l'autonomie complète.

---

<a id="parcours-b"></a>

## Parcours B : SRE / Fiabilité

**Objectif professionnel** : participer à l'astreinte et à la fiabilité d'un service : mesurer, définir des objectifs de niveau de service, gérer les incidents.

**Durée totale estimée** : ≈ 104 h (≈ 117 h avec l'extension FinOps).

```mermaid
flowchart LR
    A["Parcours A<br/>00 à 12"] --> M10["10 Monitoring"] --> M11["11 SRE"] --> M13["13 IaC"] --> M15["15 GitOps"] --> M16["16 DevSecOps"]
    M13 -.->|optionnel| M14["14 Cloud AWS"] -.-> M18["18 FinOps"]
```

**Séquence** :

1. Le [parcours A](#parcours-a) en entier (00 → 12).
2. [10 Monitoring et observabilité](./10-monitoring-observabilite/README.md)
3. [11 SRE](./11-sre-pratiques/README.md)
4. [13 IaC](./13-iac/README.md) *(requis pour 15)*
5. [15 GitOps](./15-gitops-argocd/README.md) *(requis pour 16)*
6. [16 DevSecOps](./16-devsecops/README.md)
7. *Optionnel* : [14 Cloud AWS](./14-cloud-aws/README.md) puis [18 FinOps](./18-finops/README.md) (le 18 exige le 14).

> ⚠️ **Écart avec le plan initial « A + 10 → 11 → 16 »** : le module 16 exige le 15, qui exige le 13 (voir la [matrice](./PREREQUISITES.md)). Ces deux modules sont donc ajoutés avant le 16. Si vous préférez rester court, **arrêtez-vous après le 11** : la partie SRE est alors complète et le 16 devient une extension.

**Compétences à la sortie** :
- Instrumenter et surveiller un service : PromQL, tableaux de bord Grafana, alertes, logs Loki, traces OpenTelemetry.
- Définir des SLI et des SLO, calculer un budget d'erreur.
- Conduire un incident, écrire un postmortem et un runbook, pratiquer le chaos engineering.
- Décrire une infrastructure en code et la faire converger par GitOps ; connaître les contrôles de sécurité de la supply chain.

**Ce que ce parcours ne couvre pas** :
- Le cloud public en pratique (sauf extension 14), les plateformes internes.
- L'astreinte réelle : on s'entraîne sur des scénarios, pas sur un système en production avec de vrais utilisateurs.
- Les outils d'alerting et de gestion d'incident commerciaux (PagerDuty, Opsgenie…).
- L'analyse de performance applicative approfondie (profilage, bases de données).

---

<a id="parcours-c"></a>

## Parcours C : Cloud / Platform Engineer

**Objectif professionnel** : provisionner une infrastructure cloud en code et construire une plateforme interne en libre-service.

**Durée totale estimée** : ≈ 100 h.

```mermaid
flowchart LR
    A["Parcours A<br/>00 à 12"] --> M13["13 IaC"] --> M14["14 Cloud AWS"] --> M15["15 GitOps"] --> M16["16 DevSecOps"] --> M17["17 Platform Eng."]
```

**Séquence** :

1. Le [parcours A](#parcours-a) en entier (00 → 12).
2. [13 IaC](./13-iac/README.md)
3. [14 Cloud AWS](./14-cloud-aws/README.md)
4. [15 GitOps](./15-gitops-argocd/README.md)
5. [16 DevSecOps](./16-devsecops/README.md) *(requis pour 17)*
6. [17 Platform Engineering](./17-platform-engineering/README.md)

> ⚠️ **Écart avec le plan initial « A + 13 → 14 → 15 → 17 »** : le module 17 exige le 16 (DevSecOps). Il est donc inséré avant le 17.

**Compétences à la sortie** :
- Décrire une infrastructure avec Terraform / OpenTofu et la configurer avec Ansible ; détecter la dérive.
- Comprendre IAM, VPC, calcul et stockage AWS (ateliers sur LocalStack).
- Faire converger un cluster par GitOps (Argo CD, ApplicationSets, Kustomize/Helm).
- Poser des garde-fous (signature, politiques Kyverno) et les encapsuler dans une plateforme (Backstage, Crossplane, golden paths).

**Ce que ce parcours ne couvre pas** :
- L'observabilité et la fiabilité (modules 10 et 11), pourtant indispensables pour exploiter une plateforme.
- Les autres clouds (Azure, GCP) ; AWS n'est vu que sur LocalStack, pas sur un vrai compte.
- Les coûts en détail : le module 14 en donne une introduction, le [18 FinOps](./18-finops/README.md) est une extension.
- L'exploitation réelle d'une plateforme à grande échelle (multi-comptes, conformité, support aux équipes).

---

<a id="parcours-d"></a>

## Parcours D : DevSecOps

**Objectif professionnel** : intégrer la sécurité dans la chaîne de livraison : supply chain, signature, politiques, secrets.

**Durée totale estimée** : ≈ 86 h (≈ 99 h avec l'extension FinOps).

```mermaid
flowchart LR
    A["Parcours A<br/>00 à 12"] --> M13["13 IaC"] --> M15["15 GitOps"] --> M16["16 DevSecOps"]
    M13 -.->|optionnel| M14["14 Cloud AWS"] -.-> M18["18 FinOps"]
```

**Séquence** :

1. Le [parcours A](#parcours-a) en entier (00 → 12).
2. [13 IaC](./13-iac/README.md)
3. [15 GitOps](./15-gitops-argocd/README.md)
4. [16 DevSecOps](./16-devsecops/README.md)
5. *Optionnel* : [14 Cloud AWS](./14-cloud-aws/README.md) puis [18 FinOps](./18-finops/README.md) (le 18 exige le 14).

**Compétences à la sortie** :
- Produire et analyser un SBOM, scanner des images.
- Signer et vérifier des artefacts (cosign), imposer des politiques d'admission (Kyverno).
- Gérer les secrets dans un flux GitOps, appliquer le durcissement CIS.
- Intégrer ces contrôles dans un pipeline CI/CD.

**Ce que ce parcours ne couvre pas** :
- Les tests d'intrusion, la sécurité offensive et la réponse à incident de sécurité.
- La conformité réglementaire (ISO 27001, SOC 2, RGPD) : on voit des contrôles techniques, pas des audits.
- La sécurité applicative en profondeur (SAST/DAST avancés, modélisation de menaces).
- La sécurité propre au cloud (IAM AWS) si vous omettez le module 14.

---

<a id="parcours-e"></a>

## Parcours E : Complet

**Objectif professionnel** : couvrir l'ensemble du cursus, du premier `ls` aux pratiques SRE, en passant par la plateforme et les coûts.

**Durée totale estimée** : ≈ 126 h.

```mermaid
flowchart LR
    M00["00"] --> M01["01"] --> M02["02"] --> M03["03"] --> M04["04"] --> M06["06"] --> M05["05"] --> M07["07"] --> M08["08"] --> M09["09"]
    M09 --> M12["12"] --> M13["13"] --> M14["14"] --> M15["15"] --> M16["16"] --> M17["17"] --> M18["18"] --> M10["10"] --> M11["11"]
```

**Séquence (ordre pédagogique)** :

1. [00 Installation](./00-installation-ubuntu-vm/README.md)
2. [01 Linux fondamentaux](./01-linux-fondamentaux/README.md)
3. [02 Linux intermédiaire](./02-linux-intermediaire/README.md)
4. [03 Linux avancé](./03-linux-avance/README.md)
5. [04 Linux expert](./04-linux-expert/README.md)
6. [06 Réseaux DevOps](./06-reseaux-devops/README.md)
7. [05 Outils DevOps](./05-devops-outils/README.md)
8. [07 Git branching interactif](./07-git-branching-interactif/README.md)
9. [08 Docker approfondi](./08-docker-approfondi/README.md)
10. [09 Kubernetes approfondi](./09-kubernetes-approfondi/README.md)
11. [12 CI/CD](./12-cicd/README.md)
12. [13 IaC](./13-iac/README.md)
13. [14 Cloud AWS](./14-cloud-aws/README.md)
14. [15 GitOps](./15-gitops-argocd/README.md)
15. [16 DevSecOps](./16-devsecops/README.md)
16. [17 Platform Engineering](./17-platform-engineering/README.md) *(senior)*
17. [18 FinOps](./18-finops/README.md) *(senior)*
18. [10 Monitoring et observabilité](./10-monitoring-observabilite/README.md)
19. [11 SRE](./11-sre-pratiques/README.md)

**Compétences à la sortie** : toutes celles des parcours A à D, plus la conception d'une plateforme interne et la maîtrise des coûts (OpenCost, rightsizing, gouvernance).

**Ce que ce parcours ne couvre pas** :
- L'expérience de production : aucun parcours ne remplace des années d'exploitation réelle.
- Les clouds autres qu'AWS, les bases de données et le stockage applicatif en profondeur, le développement logiciel.
- Les ateliers Killercoda de ces modules n'ont pas tous été exécutés de bout en bout : certains outils changent vite, vérifiez les versions avant de vous y fier.
