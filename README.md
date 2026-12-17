# Security Camera Recording

Projet d'automatisation Siemens **TIA Portal V17** pour une application de
sécurité basée sur un automate programmable S7-1200.

> Ce dépôt contient les fichiers internes générés par TIA Portal. Il ne
> représente pas un projet logiciel standard et ne doit pas être modifié
> directement avec un éditeur de texte ou un système de contrôle de version
> en dehors de TIA Portal.

## Aperçu

Le projet porte le nom **Security Camera Recording** et utilise la version de
compatibilité **17.0.0.0**.

Les éléments identifiables dans les métadonnées internes indiquent notamment :

- un automate **Siemens S7-1200** ;
- un **CPU 1214C AC/DC/Rly** ;
- la référence matérielle `6ES7 214-1BG40-0XB0` ;
- une communication Ethernet ;
- des alarmes PLC ;
- des données internes nommées `camera`, `security_light`, `tag_1` et `tag_2`.

Ces éléments doivent être interprétés comme des informations de configuration
présentes dans le projet, sans supposer davantage de logique fonctionnelle.

## Architecture fonctionnelle probable

```mermaid
flowchart LR
    CAM[Caméra / dispositif de sécurité] -->|Signal ou information réseau| PLC[CPU S7-1200]
    PLC -->|Gestion des états| LOGIC[Logique de sécurité]
    PLC -->|Sorties / commandes| LIGHT[Security light]
    PLC -->|Alarmes PLC| HMI[Supervision éventuelle]
    LOGIC --> RECORD[Enregistrement / déclenchement à confirmer]
```

La partie **enregistrement** ne peut pas être confirmée avec certitude à partir
des fichiers disponibles seuls : vérifier les blocs PLC et les écrans HMI dans
TIA Portal pour obtenir la description exacte.

## Structure du projet

| Élément | Rôle |
| --- | --- |
| `Security Camera Recording.ap17` | Descripteur principal du projet TIA Portal |
| `System/` | Données système, plug-ins et métadonnées techniques |
| `XRef/` | Base SQLite des références croisées entre objets |
| `Vci/` | Métadonnées de contrôle d'intégrité et de version |
| `IM/SearchIndex/` | Index interne utilisé pour la recherche dans TIA Portal |
| `AdditionalFiles/` | Fichiers techniques additionnels |

## Prérequis

Pour ouvrir, compiler ou télécharger le projet, utiliser :

- **TIA Portal V17** ou une version compatible ;
- le package Siemens correspondant à l'automate S7-1200 ;
- éventuellement les pilotes/projets HMI requis ;
- les droits d'accès réseau vers l'automate cible ;
- une sauvegarde complète du projet avant toute modification.

Le strict fonctionnement hors ligne du projet dépend des composants matériels
et licences installés dans TIA Portal.

## Ouvrir le projet

1. Ouvrir **TIA Portal V17**.
2. Sélectionner **Ouvrir un projet**.
3. Choisir `Security Camera Recording.ap17`.
4. Vérifier la compatibilité du projet et résoudre les éventuelles dépendances
   de matériel.
5. Ouvrir le réseau des appareils pour identifier le CPU et ses modules.
6. Parcourir les blocs PLC, les tables de variables, les alarmes et les écrans
   avant toute connexion à un équipement réel.

## Vérifications recommandées

Avant mise en marche :

- [ ] Identifier précisément tous les périphériques configurés.
- [ ] Vérifier les adresses des entrées, sorties et communications.
- [ ] Contrôler les noms et types des tags.
- [ ] Tester les transitions d'alarme hors ligne.
- [ ] Vérifier les protections physiques de la caméra.
- [ ] Valider les règles de stockage, de confidentialité et de conservation des
      données si l'enregistrement est activé.
- [ ] Utiliser un mode de simulation ou un laboratoire avant la production.
- [ ] Conserver une sauvegarde archivée avant chaque modification.

## Sécurité et fonctionnement

Ne téléchargez pas automatiquement ce projet sur un automate en production.

Toute modification doit être validée pour garantir :

- l'arrêt contrôlé de l'équipement ;
- l'absence de comportement inattendu ;
- la protection des personnes ;
- la conformité aux normes locales ;
- la sécurité du réseau industriel ;
- la gestion correcte des vidéos et données personnelles.

## Organisation Git recommandée

TIA Portal produit de nombreux fichiers internes binaires ou générés. Git est
utile pour sauvegarder des versions complètes, mais les comparaisons de code
classique ne seront pas toujours pertinentes.

Recommandations :

- archiver une copie complète du projet avant les modifications majeures ;
- utiliser des archives TIA Portal lorsque possible ;
- conserver les fichiers sous un dossier local synchronisé avec précaution ;
- éviter les modifications simultanées du même projet ;
- fermer TIA Portal avant toute synchronisation OneDrive ou sauvegarde Git ;
- éviter de mettre des mots de passe, clés ou certificats dans le projet.

## État actuel

- Projet identifié : **TIA Portal V17**
- Automate détecté : **S7-1200**
- CPU détecté : **CPU 1214C AC/DC/Rly**
- Référence détectée : **6ES7 214-1BG40-0XB0**
- Variables identifiées : `camera`, `hw_device`, `security_light`, `tag_1`, `tag_2`
- HMI, blocs PLC détaillés et flux d'enregistrement : à vérifier directement
  dans TIA Portal
