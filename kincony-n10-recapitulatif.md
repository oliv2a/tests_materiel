# KinCony N10 – Récapitulatif des travaux

| Champ | Valeur |
|---|---|
| Matériel | KinCony N10, compteur d'énergie alternatif 10 voies |
| Période | 04/11/2026 au 01/12/2026 |
| État final | Opérationnel en réseau filaire ; fonction radio non exploitable pour l'objectif visé |
| Mise à jour | 01/12/2026 |

## 1. Objectif poursuivi

Intégrer le N10 à un réseau de mesure, avec remontée des données vers un serveur local, et évaluer la possibilité d'utiliser sa liaison radio vers une passerelle mise en œuvre séparément.

## 2. Chronologie des travaux

| Étape | Constat | Suite donnée |
|---|---|---|
| Inventaire du matériel | Carte annoncée avec module radio et antenne | Caractéristiques relevées sur la documentation du fabricant |
| Contrôle des capteurs de courant prévus | Capteurs à secondaire de forte intensité, incompatibles avec les entrées de la carte | Capteurs de rapport adapté commandés |
| Identification du module radio | Module de bande basse, incompatible avec la bande visée | Module de bande haute commandé |
| Mise en service réseau | Carte invisible sur le réseau, afficheur figé | Diagnostic par liaison série |
| Diagnostic série | Programme de test d'usine en place, sans fonction réseau | Installation du micrologiciel officiel |
| Installation du micrologiciel | Première tentative avec un fichier destiné à un autre modèle | Reprise avec le fichier du modèle correct |
| Accès à l'interface | Adresse obtenue, interface accessible | Configuration de base appliquée |
| Montage du nouveau module radio | Bande haute reconnue par l'interface | Analyse du protocole radio |
| Analyse du protocole radio | Protocole propriétaire, non interopérable avec une passerelle normalisée | Fonction radio laissée inactive |

## 3. Diagnostics marquants

### 3.1 Capteurs de courant

Les entrées de mesure de la carte attendent des capteurs à sortie en milliampères, de rapport normalisé. Un capteur à secondaire de forte intensité délivre un signal très supérieur à ce que l'entrée accepte.

**Enseignement** : vérifier le rapport **et** la nature de la sortie indiqués sur l'étiquette du capteur avant tout raccordement, et retenir un calibre adapté au courant réellement mesuré.

**Précaution** : un capteur à secondaire de forte intensité ne doit jamais rester en circuit ouvert autour d'un conducteur en charge.

### 3.2 Bande de fréquence du module radio

L'examen du module livré, à la loupe binoculaire, a montré une puce et un circuit prévus pour une bande inférieure à celle visée. Le tableau de fréquences sérigraphié au dos du circuit ne comportait aucune position correspondant à la bande recherchée.

**Enseignement** : la seule référence de la puce ne suffit pas ; vérifier le marquage du circuit, celui de l'antenne, et confirmer la bande auprès du vendeur à la commande.

### 3.3 Programme d'usine sans fonction réseau

La carte démarrait, l'afficheur restait sur le logo, et aucune adresse n'était attribuée. La liaison série a montré un programme de test lisant en boucle des entrées et affichant des trames brutes, sans aucune initialisation réseau.

**Enseignement** : lorsqu'une carte démarre sans remplir sa fonction annoncée, la liaison série de diagnostic permet de distinguer une panne matérielle d'un programme inadapté.

### 3.4 Installation du micrologiciel

La première écriture a été réalisée avec un fichier destiné à un autre modèle de la gamme. L'opération s'est déroulée sans erreur, mais la carte n'a pas retrouvé sa fonction.

**Enseignement** : l'outil de programmation ne vérifie pas la correspondance entre le fichier et le modèle. Contrôler le nom du fichier avant l'écriture, puis vérifier le modèle affiché par l'interface après redémarrage.

### 3.5 Nature du protocole radio

La fonction radio de la carte met en œuvre un protocole propriétaire du fabricant, prévu pour relier deux de ses cartes entre elles, l'une en rôle serveur, l'autre en rôle client.

Ce protocole ne comporte ni procédure de connexion normalisée, ni gestion de clés, ni format de trame compatible avec une passerelle de réseau étendu à basse consommation.

**Enseignement** : partager la même modulation radio et la même bande de fréquence ne suffit pas à l'interopérabilité ; c'est le protocole de niveau supérieur qui la détermine. Vérifier ce point avant de retenir un matériel pour une architecture donnée.

## 4. Configuration retenue

| Paramètre | Valeur |
|---|---|
| Micrologiciel | Version officielle du fabricant pour ce modèle |
| Raccordement | Réseau filaire, adresse attribuée par le routeur |
| Accès | Interface web, identifiants modifiés |
| Heure | Fuseau local, heure d'été activée |
| Fonction radio | Inactive |
| Sauvegarde | Configuration exportée |

## 5. État des fonctions

| Fonction | État |
|---|---|
| Alimentation et démarrage | ✅ Validée |
| Afficheur | ✅ Validé |
| Réseau filaire et interface web | ✅ Validée |
| Liaison série de diagnostic | ✅ Validée |
| Installation du micrologiciel | ✅ Validée |
| Reconnaissance du module radio de bande haute | ✅ Validée |
| Mesure de courant | ⬜ En attente des capteurs |
| Mesure de tension | ⬜ Non raccordée |
| Liaison radio vers une passerelle normalisée | ❌ Non réalisable avec ce micrologiciel |

## 6. Voies possibles pour la remontée des mesures

| Voie | Principe | Effort | Observation |
|---|---|---|---|
| Réseau filaire | Remontée vers un serveur local par messagerie applicative | Faible | Retenue ; fonctionne avec le micrologiciel d'origine |
| Radio propriétaire | Liaison vers une seconde carte du même fabricant, elle-même raccordée au réseau | Moyen | Suppose l'acquisition d'une seconde carte |
| Nœud normalisé | Remplacement du programme par un développement spécifique | Élevé | Perte de l'interface d'origine |

## 7. Enseignements transposables

1. Vérifier la bande de fréquence réelle d'un module radio avant toute mise en service, et non la seule référence commerciale.
2. Vérifier la nature et le rapport d'un capteur de mesure avant raccordement à une entrée.
3. Distinguer la modulation radio du protocole réseau : deux matériels d'une même bande ne dialoguent pas nécessairement.
4. Recourir à la liaison série de diagnostic dès qu'une carte démarre sans remplir sa fonction.
5. Contrôler la correspondance entre le fichier de micrologiciel et le modèle exact de la carte.
6. Définir l'architecture de communication visée avant l'achat des éléments radio.

## 8. Points en attente

- Réception et raccordement des capteurs de courant de rapport adapté.
- Raccordement de la voie de mesure de tension, hors tension et dans un tableau protégé.
- Mise en service de la passerelle et du serveur local, destinés aux équipements utilisant le protocole normalisé.
- Choix définitif de la voie de remontée des mesures du N10.
