# Documentation pour les développeurs

Bienvenue dans la documentation technique du projet de répartition équitable des salles. Cette section est destinée aux développeurs qui souhaitent comprendre l'architecture du projet et contribuer à son développement.

## Architecture du projet

### Composants Principaux

Notre projet est basé sur une architecture en microservices, Comprenant les principaux composants suivants :

- **Frontend :** Développé en React.js et vite avec axios, responsable de l'interface utilisateur.
- **Backend :** Construit avec Node.js v18.14.0 et Express, responsable de l'API.
- **Base de Données :** sqlite3 est utilisé pour stocker les données de manière persistante.

### Diagramme d'Architecture

<img width="492" alt="Capture d’écran 2024-01-11 à 15 34 23" src="https://github.com/Ylucasb/Hackathon/assets/112933177/985d7e98-81d2-41dd-8961-b9ae7c2ab8fe">


## Installation et Configuration


Suivez ces étapes pour configurer l'environnement de développement sur votre machine :

### Prérequis

- Node.js (version 14.18.0 recommandée)
- npm (gestionnaire de paquets Node.js)

### Instructions d'Installation

- Clonez le dépôt depuis GitHub :
   ```bash
   git clone https://github.com/Ylucasb/Hackathon.git
 
### Lancement back
- `cd Back/`
- `npm init -y`
- rajouter : "type": "module" dans le fichier /Back/package.json
- `npm install express`
- `npm install cors`
- `npm install sqlite3`
- `npm install helmet`
- `npm install joi`
- `npm install node-schedule`
- `node ./Init/init.js`
- `node ./Init/seeder.js`
- `node ./Server/server.js` (lancement serveur)

### Lancement front
- `cd Front/`
- `npm install vite`
- `npm install react-router-dom`
- `npm install js-cookie`
- `npm install axios`
- `npm run dev` (lancement serveur)

## API et Routes

### Routes Principales

#### `GET /isAdmin`

- **Description :** Permet de savoir si l'utilisateur connecter est chef d'un groupe ou non
- **Réponse :** Retourne en format json true si l'utilisateur est un chef d'équipe et false s'il les pas

#### `GET /isLeader`

- **Description :** Permet de savoir si l'utilisateur connecter est administrateur ou non
- **Réponse :** Retourne en format json true si l'utilisateur est un administrateur et false s'il les pas

#### `POST /Connection`

- **Description :** Permet de se connecter depuis le site internet de manière sécuriser 
- **Paramètres :** Prend en paramètre une adresse email et un mot de passe
- **Réponse :** Retourne un JWT token

#### `GET /location`

- **Description :** Permet de récupérer la salle attribuer a l'utilisateur connecter 
- **Réponse :** Retourne au format json la salle de l'utilisateur connecter

#### `GET /allLocation`

- **Description :** Permet de récupérer toutes les attributions de salles par les administrateurs
- **Réponse :** Retourne au format json de toutes les attributions de salles 

#### `GET /admin`

- **Description :** Permet de récupérer touts les problèmes et les reservation de salles seulement en tant qu'administrateur
- **Réponse :** Retourne au format json de touts les problèmes et attribution de salles

#### `GET /Issues`

- **Description :** Permet de récupérer touts les problèmes ainsi que le nom groupe en ayant fait la demande 
- **Réponse :** Retourne au format json des problèmes et le groupe qui en as fait la demande

#### `POST /request`

- **Description :** Permet d'ajouter une demande de salle, disponible uniquement pour les chefs de projets 
- **Paramètres :** Prend en paramètre le nombre de personne dans le projet, le nombre prise et d'ordinateur 3D nécessaire ainsi que la nécessité ou non d'un tableau blanc et d'un video projeteur et d'une note.
- **Réponse :** Retourne statue 201

#### `POST /note`

- **Description :** Permet d'ajouter une note a une demande d'allocation de salle
- **Paramètres :** Prend en paramètre une chaine de caractère 
- **Réponse :** Retourne statue 