# OSCrown Media System by TRINITY

Version prototype : **0.0.1** (voir `OSC_VERSION`). Interface automobile native pour Linux, adaptée à un projet MINI R50. La version 1 sera réservée à la première installation dans une MINI réelle.

Based on LIVI by Lasse Heitgres (https://github.com/f-io/LIVI)

Fork basé sur LIVI 10.8.0, révision `35223bff6ac9e6da2372e6eaa512fd3b87be95b0`. Documentation amont : [README-LIVI.md](README-LIVI.md). Licence GPL-3.0-or-later et mentions additionnelles conservées dans LICENSE et NOTICE. Modifications OSCrown : © 2026 Tony BONNIN.

## État du prototype

Accueil d'applications, menu inspiré MINI R50, animation MINI, lecteur multimédia local, date locale et personnalisation visuelle. Compilation et affichage vérifiés dans une VM Alpine Linux. Les fonctions véhicule, Bluetooth, Wi-Fi matériel et CarPlay sur matériel réel ne sont pas validés par cette démonstration ; les fonctions indisponibles sont indiquées dans l'interface. Une connexion VNC ne transporte pas le son de cette démonstration.

## Construction

Suivre les prérequis Linux documentés par LIVI, puis depuis `native` :

```sh
CARGO_BUILD_JOBS=2 CARGO_INCREMENTAL=0 CARGO_PROFILE_RELEASE_DEBUG=0 LIVI_VERSION=10.8.0 cargo build --release --locked -p livi-output -p livi-helperd -p livi-core -p livi-ui -p livi-compositor --bin LIVI
```

Cette commande compile l'interface native et conserve les fonctionnalités communes aux composants de LIVI. `OSC_VERSION` fournit la version affichée par OSCrown ; LIVI_VERSION conserve la version technique amont.

## Publication et versions

Le watcher privé de l'infrastructure contrôle une liste explicite de sources, attend leur stabilité, vérifie les secrets potentiels et compile avant chaque publication par l'API GitHub. Les versions suivantes incrémentent uniquement le dernier nombre : 0.0.1, 0.0.2, etc. Les fichiers inconnus de la liste de publication ne sont pas ajoutés automatiquement. Aucun jeton ni accès à l'infrastructure n'est nécessaire pour lire ou compiler ce dépôt.

Les configurations actives, mots de passe, clés, médias personnels, sauvegardes, journaux et binaires de compilation ne font pas partie de cette publication. Les visuels MINI/BMW sont des références de marque pour ce prototype, sans affiliation ni certification constructeur ; la licence du logiciel ne confère pas de droits sur les marques.
