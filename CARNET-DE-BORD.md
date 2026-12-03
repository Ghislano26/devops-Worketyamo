# Carnet de bord de maintenance

> Ce carnet suit les problèmes rencontrés dans le dépôt et les correctifs apportés à sa configuration. Il complète le [journal personnel d'installation des étudiants](environnement/journaux/README.md), qui reste propre à chaque étudiant.

Pour chaque intervention, noter la date, le symptôme, la cause identifiée, le correctif et son résultat.

## 2026-12-02 — Mise en route de la VM Rocky Linux 9

### Box Rocky introuvable avec la contrainte de version Vagrant

- **Symptôme** : `vagrant up` ne trouvait pas de version VirtualBox de `rockylinux/9` correspondant à `~> 9.4`.
- **Cause** : la contrainte traitait la version de Rocky comme la version de publication de la box Vagrant ; de plus, la métadonnée du catalogue renvoyait vers une image indisponible.
- **Correctif** : `environnement/vagrant/Vagrantfile` utilise désormais l'archive VirtualBox officielle de Rocky Linux 9.9 depuis `dl.rockylinux.org`.
- **Résultat** : l'image a été téléchargée et la VM a démarré.

### Dossier partagé `/vagrant` impossible à monter

- **Symptôme** : échec `unknown filesystem type 'vboxsf'` pendant `vagrant up`.
- **Cause** : l'image de base n'avait pas les VirtualBox Guest Additions requises pour le partage de dossiers.
- **Correctif appliqué à la machine** : installation du plugin `vagrant-vbguest`, puis redémarrage de la VM. Le Vagrantfile active sa mise à jour automatique si le plugin est présent.
- **Résultat** : le dossier du dépôt a été monté dans la VM sous `/vagrant` et le provisioning a pu continuer.

### Téléchargement de Trivy en 404

- **Symptôme** : le provisioning échouait en téléchargeant Trivy `0.56.1` depuis GitHub.
- **Cause** : l'asset épinglé par le script ne pouvait plus être récupéré.
- **Correctif** : mise à jour de `TRIVY_VERSION` à `0.77.0` dans `environnement/scripts/02-devops-tools.sh`, avec mise à jour des versions indiquées dans la documentation. Le script conserve la vérification SHA-256 publiée avec la release.
- **Résultat** : Trivy a été installé dans `/usr/local/bin`.

### Provisioning interrompu après la version de kubectl

- **Symptôme** : le provisioning affichait `Client Version: v1.30.5`, puis terminait avec une erreur.
- **Cause identifiée** : `head -n 1` pouvait fermer le tube avant la fin de la sortie de kubectl ; avec `set -o pipefail`, le pipeline pouvait être considéré en échec.
- **Correctif** : remplacement de `head -n 1` par `sed -n '1p'` pour kubectl et Trivy dans le récapitulatif de fin de `02-devops-tools.sh`.
- **Résultat** : le script est passé au provisioner de durcissement.

### Vérification finale ne trouvant pas kubectl

- **Symptôme** : les outils étaient installés sous `/usr/local/bin`, mais le provisioner `verification` indiquait `ERREUR : kubectl non installé`.
- **Cause** : le `PATH` du shell de vérification n'incluait pas `/usr/local/bin`.
- **Correctif** : ajout de `/usr/local/bin` au `PATH` dans le provisioner final du `Vagrantfile` ; les appels aux exécutables dans le provisioner DevOps utilisent aussi leurs chemins explicites.
- **Résultat** : vérification réussie avec `Environnement prêt.` ; connexion à la VM confirmée par `vagrant ssh`.

### Contrôle des prérequis CPU et groupe `wheel`

- **Symptôme** : le contrôle d'installation affiche `KO CPU` et `KO sudo (wheel)`.
- **Cause confirmée pour `wheel`** : le provisioning ne garantissait pas que le compte `vagrant` appartienne au groupe `wheel`.
- **Correctif** : ajout de `usermod -aG wheel vagrant` à `environnement/scripts/01-base.sh`.
- **Résultat** : à confirmer après relance du provisioner et nouvelle connexion. Le contrôle CPU reste à diagnostiquer ; le Vagrantfile demande déjà 2 vCPU.

## Modèle pour les prochaines interventions

### AAAA-MM-JJ — Titre du problème

- **Symptôme** : message d'erreur ou comportement observé.
- **Cause** : cause confirmée ou investigation restante.
- **Correctif** : fichiers/commandes modifiés.
- **Résultat** : vérification effectuée et statut.
