# Documentation pour les Développeurs

Bienvenue dans la documentation technique du projet de répartition équitable des salles. Cette section est destinée aux développeurs qui souhaitent comprendre l'architecture du projet et contribuer à son développement.

## Architecture du Projet

### Composants Principaux

Notre projet est basé sur une architecture en microservices, comprenant les principaux composants suivants :

- **Frontend :** Développé en React.js et vite avec axios, responsable de l'interface utilisateur.
- **Backend :** Construit avec Node.js v18.14.0 et Express, gère la logique métier.
- **Base de Données :** sqlite3 est utilisé pour stocker les données de manière persistante.

### Diagramme d'Architecture

![Diagramme d'Architecture](lien-du-diagramme.png)


## Installation et Configuration

Suivez ces étapes pour configurer l'environnement de développement sur votre machine :

### Prérequis

- Node.js (version 14.18.0 recommandée)
- npm (gestionnaire de paquets Node.js)

### Instructions d'Installation

1. Clonez le dépôt depuis GitHub :
   ```bash
   git clone https://github.com/Ylucasb/Hackathon.git
 
### Lancement back
- `cd Back/`
- `npm init -y`
- rajouter : "type": "module" dans le fichier /Back/package.json
- `npm install express --save`
- `npm install cors`
- `npm install sqlite3`
- `node ./Server/server.js` (lancement serveur)

### Lancement front
- `cd Front/`
- `npm install vite`
- `npm install react-router-dom`
- `npm install js-cookie`
- `npm install axios`
- `npm run dev` (lancement serveur)