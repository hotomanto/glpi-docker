# GLPI Docker Lab

Ce projet contient une configuration **Docker Compose** générique pour déployer rapidement un environnement **GLPI** (Gestionnaire Libre de Parc Informatique). 

Il est spécialement conçu pour les élèves d'une école dans le cadre de leurs laboratoires de gestion d'infrastructure.

## 🚀 Composition de la stack

La stack est composée de deux services principaux :

1.  **GLPI** (Image: `diouxx/glpi`) : L'application web GLPI.
2.  **MariaDB** (Image: `mariadb:10.11`) : La base de données pour stocker les informations.

### Réseau
Un réseau privé `glpi_net` (172.16.0.0/24) est créé pour permettre la communication entre le serveur web et la base de données avec des IPs statiques :
- **Base de données** : 172.16.0.10
- **GLPI** : 172.16.0.20

## 🛠️ Installation et Utilisation

### Prérequis
- [Docker](https://docs.docker.com/get-docker/) installé sur votre machine.
- [Docker Compose](https://docs.docker.com/compose/install/) (inclus dans Docker Desktop).

### Lancement
1. Clonez ce dépôt ou téléchargez les fichiers.
2. Ouvrez un terminal dans le dossier du projet.
3. Lancez la stack avec la commande suivante :
   ```bash
   docker-compose up -d
   ```
4. Attendez quelques instants que les conteneurs démarrent (le service GLPI attend que la base de données soit prête).

### Accès
- **Interface Web GLPI** : [http://localhost:8084](http://localhost:8084)
- **Identifiants par défaut** :
  - Utilisateur : `glpi`
  - Mot de passe : `glpi`

## 🔑 Informations de connexion (Génériques)

Conformément à l'usage en laboratoire, les mots de passe sont génériques :

- **Base de données root** : `ChangeMeRootPassword`
- **Utilisateur DB GLPI** : `glpi` / `ChangeMeGlpiPassword`
- **Nom de la base** : `glpi`

## 📂 Structure des fichiers

- `docker-compose.yml` : Fichier de configuration de la stack.
- `db/` : Dossier créé automatiquement pour la persistence des données MariaDB (ignoré par Git).
- `data_glpi/` : Dossier créé automatiquement pour la persistence des fichiers GLPI (ignoré par Git).

---
*Ce dépôt est mis à disposition pour faciliter vos travaux pratiques. N'oubliez pas de sauvegarder vos données si nécessaire !*
