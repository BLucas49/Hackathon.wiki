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

- Node.js (version 14.x recommandée)
- npm (gestionnaire de paquets Node.js)
- PostgreSQL (version 13.x recommandée)

### Instructions d'Installation

1. Clonez le dépôt depuis GitHub :
   ```bash
   git clone https://github.com/votre-utilisateur/nom-du-projet.git
