# Passerelle LoRaWAN – WM1302 sur Raspberry Pi 4

| Champ | Valeur |
|---|---|
| Référence | Seeed WM1302 LoRaWAN Gateway Module SPI EU868 + WM1302 Pi HAT + kit antenne |
| Hôte | Raspberry Pi 4 Model B 8 Go |
| Quantité | 1 |
| État | Testé et opérationnel |
| Mise à jour | 02/12/2026 |
| Document associé | `serveur-chirpstack.md` |

## 1. Caractéristiques générales

| Caractéristique | Valeur |
|---|---|
| Processeur de bande de base | Semtech SX1302, 8 canaux simultanés, tous facteurs d'étalement en parallèle |
| Bande de fréquence | EU868 (863-870 MHz) |
| Sensibilité | −125 dBm à SF7, −139 dBm à SF12 |
| Puissance d'émission | Jusqu'à 26 dBm sous 3,3 V |
| Format et interface | Mini-PCIe 52 broches, liaison SPI, antenne U.FL |

## 2. Fabricant

- **2.1 Nom** : Seeed Technology Co., Ltd (circuit : Semtech)
- **2.2 Site web** : https://www.seeedstudio.com

## 3. Applications

- Réseau LoRaWAN privé sur un site, indépendant de tout opérateur
- Couverture locale pour capteurs répartis sur un bâtiment ou un terrain
- Banc d'essai pour la mise au point d'équipements LoRaWAN
- Mesure de portée et de qualité de liaison
- Support de formation sur les réseaux étendus à basse consommation

## 4. Procédures de test unitaire

### 4.0 Principe de l'installation

Le module ne contient aucun logiciel. Le Raspberry Pi doit assurer trois fonctions :

1. **Piloter le matériel** : alimenter le module, le réinitialiser, dialoguer avec lui sur le bus SPI. C'est le rôle du pilote `sx1302_hal`, publié par le fabricant du circuit sous forme de code source à compiler.
2. **Écouter et relayer** : configurer les canaux radio, recevoir les messages en permanence et les transmettre au serveur réseau par le réseau IP. C'est le rôle du programme `lora_pkt_fwd`, issu du même pilote.
3. **Fonctionner sans intervention** : le relais doit démarrer avec la machine et se relancer en cas d'arrêt inopiné, d'où son installation comme service système.

La procédure ci-après suit cet ordre : préparation du système, pilotage matériel, vérification du dialogue, configuration du relais, puis automatisation.

### 4.1 Préparation du système

**Objet** : disposer d'un système propre, dédié à la passerelle, accessible à distance.

1. Préparer une carte mémoire avec l'utilitaire officiel du fabricant de la carte : système en version allégée 64 bits, nom d'hôte explicite, compte et mot de passe définis, accès distant activé.
2. Monter la carte, raccorder le réseau filaire, mettre sous tension.
3. Ouvrir une session à distance, puis mettre le système à jour et redémarrer.

**Remarque** : une installation allégée suffit, la passerelle n'ayant pas besoin d'environnement graphique. Une carte mémoire dédiée permet de conserver intacte une éventuelle configuration antérieure de la machine.

### 4.2 Activation des interfaces matérielles

**Objet** : le module dialogue par le bus SPI et lit une mémoire d'identification par le bus I²C. Ces deux bus sont désactivés par défaut.

1. Lancer l'outil de configuration du système.
2. Activer successivement le bus **SPI** et le bus **I²C**.
3. Redémarrer pour que les réglages prennent effet.

### 4.3 Installation du pilote

**Objet** : obtenir les programmes capables de piloter le circuit. Ils sont distribués en code source et doivent être compilés sur la machine, pour son processeur.

1. Installer les outils de compilation et l'outil de récupération de code source.
2. Récupérer le dépôt du pilote publié par le fabricant du circuit.
3. Lancer la compilation complète et vérifier l'absence d'erreur.

Deux programmes en résultent :

| Programme | Fonction |
|---|---|
| `util_chip_id` | Lit l'identifiant gravé dans le circuit : sert à valider toute la chaîne matérielle |
| `lora_pkt_fwd` | Relais de trames : écoute les canaux et transmet au serveur |

### 4.4 Adaptation du script de réinitialisation

**Objet** : au démarrage, le Pi doit alimenter le module puis lui appliquer une impulsion de réinitialisation. Ces commandes passent par trois broches du connecteur d'extension, pilotées par un script fourni avec le pilote. Ce script est écrit pour la carte de référence du fabricant du circuit, pas pour la carte support employée : les numéros de broches doivent être adaptés.

#### 4.4.1 Déterminer les broches

Méthode, applicable à toute carte support :

1. Lire les commentaires du script : ils signalent explicitement la dépendance matérielle.
2. Rechercher la table de correspondance publiée par le fabricant de la **carte support**, et non du module seul.
3. Y relever les trois signaux attendus par le script.
4. Vérifier la numérotation réelle sur la machine : certains systèmes décalent les numéros par rapport à la numérotation du fabricant de la carte.
5. Confronter au script de référence publié par le fabricant de la carte support, lorsqu'il en fournit un.
6. Valider par la lecture de l'identifiant du circuit (§ 4.5).

Signaux concernés :

| Variable du script | Signal |
|---|---|
| Réinitialisation du processeur de bande de base | Impulsion de remise à zéro |
| Validation d'alimentation | Mise sous tension du module |
| Réinitialisation de la puce auxiliaire | Remise à zéro du circuit d'écoute avant émission |

#### 4.4.2 Adapter le mécanisme d'accès

**Objet** : le script d'origine pilote les broches par une interface du noyau Linux retirée des versions récentes. Sur un système récent, toutes ses commandes échouent, avec des messages signalant l'absence du répertoire correspondant.

Deux cas :

| Situation | Conduite à tenir |
|---|---|
| Interface présente | Conserver le script d'origine et n'ajuster que les numéros |
| Interface absente | Réécrire le script avec l'utilitaire de pilotage fourni par le système |

Dans le second cas :

1. Sauvegarder le script d'origine.
2. Vérifier la présence de l'utilitaire de pilotage des broches et son bon fonctionnement sur une broche quelconque.
3. Réécrire le script en conservant la même structure et la même séquence : mise en sortie des trois broches, validation de l'alimentation, impulsion de réinitialisation du processeur de bande de base, puis de la puce auxiliaire, et remise en entrée à l'arrêt.
4. Rendre le script exécutable.
5. Le copier dans les deux dossiers des programmes qui l'appellent.

**Remarque** : le script est appelé automatiquement par les deux programmes, chacun depuis son propre dossier. Toute modification doit donc être reportée dans les deux exemplaires, sous peine d'un comportement différent entre le test et l'exploitation.

### 4.5 Vérification du dialogue avec le module

**Objet** : confirmer que la chaîne complète fonctionne — alimentation, broches de commande, bus SPI, module — avant de lancer la passerelle. Le programme de lecture d'identifiant réveille le circuit et lit son numéro de série gravé.

**Préalable** : antenne raccordée et vissée. Cette opération active la radio.

1. Lancer le programme de lecture d'identifiant avec les droits d'administration.
2. Vérifier le déroulement attendu :
   - les trois lignes de réinitialisation, **sans message d'erreur** ;
   - l'ouverture de la liaison SPI ;
   - la version du circuit ;
   - l'identifiant du concentrateur ;
   - la fermeture propre de la liaison.
3. Relever et conserver l'identifiant : il désignera la passerelle auprès du serveur.

**Interprétation des échecs**

| Message | Piste |
|---|---|
| Échec de connexion au concentrateur | Numéros de broches, ou module mal enfiché |
| Échec d'ouverture du périphérique SPI | Bus SPI non activé |
| Permission refusée | Droits d'administration manquants |
| Erreurs sur les broches, mais identifiant lu | Mécanisme d'accès obsolète : voir § 4.4.2. Le module était déjà dans un état exploitable, mais la réinitialisation n'est pas fiable |

Ce dernier cas mérite attention : le succès apparent masque un défaut qui se manifestera au premier redémarrage.

### 4.6 Configuration du relais de trames

**Objet** : indiquer au relais le plan de fréquences à employer, son identité, et l'adresse du serveur auquel transmettre.

1. Lister les fichiers de configuration fournis et retenir celui qui correspond à trois critères :

| Critère | À vérifier |
|---|---|
| Circuits d'émission-réception | Référence correspondant au module |
| Bande de fréquence | Région d'exploitation |
| Type de liaison | Version SPI ou USB du module |

2. En faire une copie sous le nom employé par défaut, en conservant l'original comme référence.
3. Dans la section de configuration de la passerelle, ajuster :

| Paramètre | Valeur |
|---|---|
| Identifiant de la passerelle | Celui relevé au § 4.5 |
| Adresse du serveur | Adresse de bouclage si le serveur est sur la même machine, adresse réseau sinon |
| Port montant | Port d'écoute du serveur |
| Port descendant | Identique au précédent |

4. Respecter strictement la syntaxe du fichier : guillemets autour des valeurs textuelles, absence de guillemets autour des valeurs numériques, virgules de séparation.

**Remarque sur l'identifiant** : trois origines sont possibles — lu dans le circuit (unicité garantie, à privilégier), dérivé de l'adresse réseau de la machine, ou choisi arbitrairement. Deux passerelles portant le même identifiant sur un même serveur entrent en conflit.

### 4.7 Premier lancement

**Objet** : observer le fonctionnement complet avant d'automatiser. Le lancement au premier plan permet de voir immédiatement toute anomalie.

1. Lancer le relais avec les droits d'administration, en lui désignant le fichier de configuration.
2. Vérifier le déroulement :
   - réinitialisation du module ;
   - configuration des canaux radio ;
   - message signalant que le concentrateur est démarré et prêt à recevoir ;
   - blocs de statistiques périodiques avec les compteurs de messages.
3. Le programme ne rend pas la main : c'est normal. L'interrompre par la combinaison d'arrêt.
4. Contrôler côté serveur que la passerelle est passée à l'état connecté.

### 4.8 Installation comme service

**Objet** : rendre la passerelle autonome. Lancé dans une session à distance, le relais s'arrête à la fermeture de celle-ci.

1. Arrêter le relais lancé au premier plan.
2. Créer une description de service précisant :
   - le dossier de travail ;
   - la commande de lancement et son fichier de configuration ;
   - le démarrage après l'initialisation du réseau ;
   - le relancement automatique en cas d'échec ;
   - les droits d'exécution nécessaires.
3. Recharger la configuration du gestionnaire de services.
4. Activer le service au démarrage, puis le lancer.
5. Vérifier qu'il est actif et contrôler que la passerelle reste connectée côté serveur.

**Contrôle complémentaire** : redémarrer la machine et vérifier que la passerelle se reconnecte seule. C'est le seul test qui valide réellement l'automatisation et la fiabilité de la réinitialisation.

### 4.9 Validation de bout en bout

**Objet** : confirmer que la passerelle reçoit **et** émet. La voie descendante est la plus délicate : elle suppose une réponse dans une fenêtre temporelle précise après le message reçu.

1. Faire rejoindre le réseau par un équipement terminal.
2. Dans l'interface du serveur, vérifier la présence des deux trames de la procédure de connexion : la demande, puis l'acceptation.
3. Vérifier que l'identifiant de la passerelle figure bien sur ces trames.
4. Faire envoyer un message applicatif par l'équipement et vérifier sa réception.
5. Relever les indicateurs de qualité radio dans le détail de la trame.

**Résultat obtenu** : puissance reçue de −77 à −92 dBm, rapport signal sur bruit de +7,5 à +14 dB, soit une marge confortable par rapport au seuil de réception.

**Lecture des indicateurs**

| Indicateur | Repère |
|---|---|
| Puissance reçue | Seuil de réception vers −125 dBm à faible facteur d'étalement ; toute valeur nettement supérieure constitue une marge |
| Rapport signal sur bruit | Valeur positive : signal nettement au-dessus du bruit ; la modulation reste exploitable jusqu'à des valeurs négatives |

Une variation d'une trame à l'autre est normale : l'équipement change de canal à chaque émission.

## 5. Limites et précautions

- Ne jamais mettre le module sous tension sans antenne raccordée : risque de destruction de l'étage de sortie.
- La bande du module, celle de l'antenne et celle du plan de fréquences du serveur doivent concorder.
- La carte support occupe le connecteur d'extension dans sa totalité : prévoir une machine dédiée, ou retenir la version à liaison USB du module si le connecteur doit rester disponible.
- Les scripts fournis avec un pilote sont écrits pour la carte de référence du fabricant du circuit : vérifier systématiquement les numéros de broches et le mécanisme d'accès avant de les employer.
- Les interfaces de pilotage des broches évoluent d'une version de système à l'autre : un script fonctionnel sur une version antérieure peut échouer silencieusement sur une version récente.
- Une lecture d'identifiant réussie malgré des erreurs de réinitialisation ne vaut pas validation : corriger les erreurs avant de poursuivre.
- L'alimentation doit couvrir la consommation de la machine et celle du module en émission : viser un modèle largement dimensionné.
- La liaison filaire est préférable à la liaison sans fil pour une passerelle : elle évite toute interaction avec la radio et offre une meilleure stabilité.
- Prévoir une dissipation thermique en fonctionnement continu.

## 6. Interfaces et raccordement

| Élément | Caractéristique |
|---|---|
| Liaison avec la machine hôte | Bus SPI, par le connecteur d'extension de la carte support |
| Identification du matériel | Bus I²C, mémoire d'identification de la carte support |
| Commandes matérielles | Trois broches : alimentation, réinitialisation du processeur de bande de base, réinitialisation de la puce auxiliaire |
| Antenne | Connecteur U.FL sur le module, prolongé vers un connecteur SMA sur la carte support |
| Réseau | Liaison filaire vers le serveur |
| Port de transmission | Port du protocole de relais de trames |

**Programmes et fichiers**

| Élément | Rôle |
|---|---|
| Pilote et bibliothèque | Dialogue avec le circuit |
| Programme de lecture d'identifiant | Validation de la chaîne matérielle |
| Relais de trames | Écoute permanente et transmission au serveur |
| Script de réinitialisation | Séquence d'alimentation et de remise à zéro |
| Fichier de configuration | Plan de fréquences, identité, adresse du serveur |
| Description de service | Démarrage automatique et surveillance |

## 7. Ressources

- Documentation du module : https://wiki.seeedstudio.com/WM1302_module/
- Documentation de la carte support : https://wiki.seeedstudio.com/WM1302_Pi_HAT/
- Pilote et programmes du fabricant du circuit : https://github.com/Lora-net/sx1302_hal
- Documentation du serveur réseau : https://www.chirpstack.io/docs/
