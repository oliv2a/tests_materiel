# Serveur réseau LoRaWAN – ChirpStack

| Champ | Valeur |
|---|---|
| Référence | ChirpStack version 4, déployé par conteneurs |
| Hôte | Raspberry Pi 4 Model B 8 Go, partagé avec la passerelle |
| État | Testé et opérationnel |
| Mise à jour | 02/12/2026 |
| Document associé | `passerelle-wm1302-pi4.md` |

## 1. Caractéristiques générales

| Caractéristique | Valeur |
|---|---|
| Nature | Serveur réseau LoRaWAN libre, exploité localement |
| Version du protocole | LoRaWAN 1.0.x et 1.1, classes A, B et C |
| Déploiement | Sept services en conteneurs, décrits par un fichier unique |
| Interfaces | Console web, interface de programmation, sortie par messagerie applicative |
| Régions | Tous les plans de fréquences, activés par configuration |

## 2. Éditeur

- **2.1 Nom** : ChirpStack, projet libre initié par Orne Brocaar
- **2.2 Site web** : https://www.chirpstack.io

## 3. Applications

- Réseau LoRaWAN privé, sans dépendance à un opérateur ni à Internet
- Maîtrise complète des clés et des données de mesure
- Banc de mise au point pour équipements et décodeurs de charge utile
- Alimentation d'une supervision locale par messagerie applicative
- Support pédagogique sur l'architecture des réseaux étendus à basse consommation

## 4. Procédures de test unitaire

### 4.0 Principe de l'installation

Un serveur réseau LoRaWAN n'est pas un programme unique. Il réunit plusieurs fonctions :

| Fonction | Rôle |
|---|---|
| Serveur réseau | Vérifie les clés, accepte les demandes de connexion, déchiffre les charges utiles, gère les sessions |
| Passerelle logicielle | Reçoit les trames envoyées par le relais de la passerelle matérielle et les publie sur la messagerie interne |
| Base de données | Conserve les équipements, les clés, l'historique |
| Cache | Mémorise les états de session, très sollicités |
| Messagerie | Transporte les messages entre services, et vers les applications |
| Interface de programmation | Permet le pilotage par des outils tiers |

Installer ces composants un à un serait long et source d'erreurs de version. Le déploiement par conteneurs résout ce point : chaque composant tourne isolé, dans une version éprouvée, et un fichier unique décrit l'ensemble et leurs liens.

La procédure suit cet ordre : installation de l'outil de conteneurs, récupération de la description, vérification de la cohérence des régions, démarrage, puis déclaration de la passerelle et des équipements.

### 4.1 Installation de l'outil de conteneurs

**Objet** : disposer du moteur qui exécutera les composants.

1. Récupérer et exécuter le script d'installation officiel, qui détecte le système et installe la version adaptée.
2. Ajouter le compte utilisateur au groupe correspondant, afin d'éviter de recourir aux droits d'administration à chaque commande.
3. Fermer puis rouvrir la session à distance : l'appartenance à un groupe n'est prise en compte qu'à l'ouverture de session.
4. Vérifier que le moteur et son outil d'orchestration répondent, sans demande de mot de passe.

### 4.2 Récupération de la description des services

**Objet** : obtenir le fichier décrivant les sept services, leurs versions et leurs liens, ainsi que leurs fichiers de configuration.

1. Récupérer le dépôt publié par l'éditeur.
2. Examiner la liste des services avant tout démarrage, pour comprendre l'architecture déployée.

**Remarque** : la description fournie convient à un usage d'essai. Un usage en production demande des ajustements, notamment sur les secrets et la persistance des données.

### 4.3 Vérification de la cohérence des régions

**Objet** : prévenir une panne silencieuse, difficile à diagnostiquer.

La passerelle logicielle publie les trames sur un canal de messagerie dont le nom commence par un préfixe de région. Le serveur réseau lit sur ce même canal. Si les deux préfixes diffèrent, les trames arrivent bien mais ne sont jamais traitées : aucun message d'erreur n'apparaît, et la passerelle semble fonctionner.

1. Relever le préfixe configuré pour la passerelle logicielle dans la description des services.
2. Relever la liste des régions activées dans la configuration du serveur réseau.
3. Vérifier que la région d'exploitation figure dans cette liste.
4. En cas de divergence, aligner le préfixe sur la région retenue.

**Attention** : plusieurs variantes de passerelle logicielle peuvent coexister dans la description, chacune pour un protocole différent. Identifier celle qui correspond au protocole employé par le relais de la passerelle matérielle, et vérifier son préfixe à elle.

### 4.4 Premier démarrage

**Objet** : télécharger les images, créer la base de données et lancer les services. Cette première opération est longue ; les suivantes sont immédiates.

1. Lancer l'ensemble des services en arrière-plan.
2. Vérifier que tous les services sont en état d'exécution.
3. Consulter le journal du serveur réseau et y repérer :
   - la création ou la mise à jour de la base de données ;
   - l'abonnement au canal de messagerie de la région d'exploitation ;
   - la mise à disposition de l'interface de la console.

**Avertissement courant** : le journal signale une configuration de secret non sécurisée. Sans conséquence sur un réseau local d'essai, ce point doit être traité avant toute exposition sur un réseau ouvert.

### 4.5 Accès à la console

**Objet** : disposer de l'interface d'administration.

1. Depuis un poste du même réseau, ouvrir l'adresse de la machine suivie du port de la console.
2. S'authentifier avec le compte initial fourni par défaut.
3. Remplacer sans délai le mot de passe initial.

### 4.6 Déclaration de la passerelle

**Objet** : le serveur n'accepte que les passerelles déclarées. Il faut lui fournir l'identifiant relevé dans le circuit de la passerelle matérielle.

1. Dans la console, ouvrir le locataire par défaut, puis la rubrique des passerelles.
2. Ajouter une passerelle en renseignant :

| Champ | Valeur |
|---|---|
| Nom | Désignation explicite de la machine |
| Identifiant sur 64 bits | Celui relevé dans le circuit |
| Intervalle de statistiques | Valeur par défaut |
| Priorité de la voie descendante | Valeur par défaut |

3. Valider.

**Remarques**

- Selon la version, un champ de région peut être proposé ou absent. Lorsqu'il est absent, la région est déduite du canal de messagerie sur lequel arrivent les trames : aucune action n'est requise.
- L'état affiché reste « jamais vue » tant que le relais de la passerelle matérielle n'a pas été lancé.
- Toute divergence sur l'identifiant, même d'un seul caractère, empêche la liaison.

### 4.7 Déclaration d'un équipement

**Objet** : dans ce serveur, un équipement appartient à une application, et son comportement est décrit par un profil. Trois éléments sont donc à créer dans l'ordre.

#### 4.7.1 Profil d'équipement

**Rôle** : décrit la version du protocole, la région et la classe de fonctionnement. Plusieurs équipements de même nature partagent un même profil.

Renseigner :

| Champ | Valeur |
|---|---|
| Nom | Désignation du type d'équipement |
| Région | Région d'exploitation |
| Version du protocole | Celle prise en charge par l'équipement |
| Révision des paramètres régionaux | Celle correspondant à cette version |
| Classes complémentaires | Désactivées sauf besoin particulier |
| Intervalle de remontée attendu | Périodicité approximative, utilisée pour l'état de l'équipement |

#### 4.7.2 Application

**Rôle** : regroupe les équipements d'un même usage et constitue le point de sortie des données.

Renseigner un nom, puis valider.

#### 4.7.3 Équipement

Renseigner :

| Champ | Valeur |
|---|---|
| Nom | Désignation de l'exemplaire |
| Identifiant d'équipement | Celui relevé sur l'équipement |
| Identifiant d'application | Celui attendu par l'équipement, souvent une suite de zéros |
| Profil | Celui créé au § 4.7.1 |

#### 4.7.4 Clé d'application

**Rôle** : secret partagé entre l'équipement et le serveur, utilisé lors de la procédure de connexion.

1. Après validation, faire générer une clé aléatoire.
2. Valider.
3. Afficher la clé au format texte hexadécimal et la conserver : elle devra être inscrite dans l'équipement.

**Remarques**

- Deux présentations sont proposées : une chaîne hexadécimale continue, adaptée aux commandes d'un équipement, et une représentation en tableau, adaptée au code source. L'ordre des octets est identique.
- La copie automatique vers le presse-papiers peut être refusée par le navigateur lorsque la page n'est pas servie en liaison chiffrée. Sélectionner le texte manuellement, ou autoriser l'accès au presse-papiers dans les paramètres du site.
- La clé enregistrée ici remplace toute clé antérieure : un équipement déjà déclaré sur un autre réseau devra être reconfiguré.

### 4.8 Mise en correspondance de l'équipement

**Objet** : l'équipement doit porter exactement les mêmes valeurs que celles déclarées dans le serveur.

1. Se connecter à l'équipement par son interface de commande.
2. Relire ses trois valeurs et les comparer une à une avec celles de la console.
3. Corriger celles qui diffèrent, puis relire pour vérification.
4. Redémarrer l'équipement pour relancer sa procédure de connexion.

**Point d'attention** : le format attendu pour l'écriture peut différer de celui de l'affichage. En cas de refus de la commande, essayer la présentation employée par l'équipement lui-même en lecture (octets séparés, ou chaîne continue), puis consulter la liste des commandes acceptées.

**Erreur fréquente** : intervertir l'identifiant d'équipement et l'identifiant d'application. L'identifiant d'application vaut souvent une suite de zéros, ce qui peut donner l'impression d'un champ à compléter. Le serveur rejette alors la demande sans répondre, et l'équipement reste en attente.

### 4.9 Validation de bout en bout

1. Dans la console, ouvrir l'équipement et son onglet des trames.
2. Vérifier la présence des deux trames de la procédure de connexion : la demande, puis l'acceptation.
3. Vérifier que l'identifiant de la passerelle figure sur ces trames : il confirme le chemin emprunté.
4. Faire envoyer un message applicatif par l'équipement.
5. Vérifier son arrivée et contrôler que les données reçues correspondent à celles envoyées.
6. Déplier le détail de la trame pour relever les indicateurs de qualité radio.

**Remarques sur la lecture de la console**

- Les onglets ne montrent pas la même chose : l'un présente les trames brutes du protocole, l'autre les événements applicatifs. Ce dernier reste vide tant qu'aucune donnée n'a été envoyée.
- Les indicateurs de qualité radio figurent dans la section des informations de réception du détail de la trame, et non dans celle décrivant l'équipement.

**Résultat obtenu** : procédure de connexion aboutie, adresse réseau attribuée, messages applicatifs reçus, qualité radio confortable.

## 5. Limites et précautions

- La description de services fournie vise l'essai : traiter les secrets, la persistance et les sauvegardes avant tout usage durable.
- Le secret de l'interface de programmation doit être remplacé par une valeur propre avant toute exposition sur un réseau ouvert.
- Le mot de passe du compte initial doit être changé dès la première connexion.
- Les clés d'application sont des secrets : les conserver hors de tout document partagé et hors de tout dépôt de code.
- La cohérence entre le préfixe de région de la passerelle logicielle et les régions activées du serveur conditionne tout le fonctionnement, sans produire d'erreur visible en cas de divergence.
- Héberger le serveur et la passerelle sur la même machine convient à un essai ; une installation durable gagne à les séparer, pour que l'indisponibilité de l'un n'entraîne pas celle de l'autre.
- La base de données croît avec l'historique : prévoir une politique de conservation et une sauvegarde.
- Sans liaison vers l'extérieur, l'horodatage dépend de l'horloge de la machine : vérifier sa synchronisation.

## 6. Interfaces et raccordement

| Interface | Rôle |
|---|---|
| Console web | Administration : passerelles, applications, équipements, suivi des trames |
| Interface de programmation | Pilotage par des outils tiers |
| Entrée des trames | Réception des messages relayés par la passerelle matérielle |
| Messagerie applicative | Sortie des données vers une supervision ou une base de données |

**Organisation des objets dans la console**

| Niveau | Contenu |
|---|---|
| Locataire | Regroupe passerelles et applications |
| Passerelle | Déclarée par son identifiant sur 64 bits |
| Profil d'équipement | Version du protocole, région, classe |
| Application | Regroupe des équipements et constitue le point de sortie |
| Équipement | Identifiants et clé, rattaché à un profil |

## 7. Ressources

- Documentation de l'éditeur : https://www.chirpstack.io/docs/
- Description de déploiement par conteneurs : https://github.com/chirpstack/chirpstack-docker
- Dépôt du projet : https://github.com/chirpstack/chirpstack
- Documentation de l'outil de conteneurs : https://docs.docker.com
