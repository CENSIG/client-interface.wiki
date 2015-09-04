# Installation

## Prérequis

### Récupérer l'image Docker

```bash
sudo docker pull sicenlr/client-interface
```

### Cloner le dépôt

```bash
git clone https://github.com/CENSIG/client-interface.git
```

### Thirdparty

* Compiler le répertoire ```node_modules/client-interface-components```:

```bash
cd node_modules/client-interface-components && npm run compile
```

* Créer le répertoire ```thirdparty``` à la racine du répertoire ```src```. Cloner dans le répertoire
```thirdparty``` le dépôt suivant:

```bash
git clone -b jeans11-tooltip https://github.com/jeans11/react-d3.git
```

* Ajouter le fichier ```apiLogin.js``` dans le répertoire ```configs```

## Mode développement

### Création du container

```bash
sudo docker run --name client_dev -d -p 3000:3000 --link alias_api:api -v /chemin/vers/source:/client-interface sicenlr/client-interface gulp dev
```

> Remplacer **alias_api** par le nom du container de l'api. Ce dernier doit être démarré.

## Mode production

### Compiler les sources

> On pourra créer un container fictif pour les opérations ci-dessous

```bash
node_modules/.bin/babel -D src/ --out-dir dist/
node_modules/.bin/webpack --config webpack_config/prod_config.js
```

### Création du container

```bash
sudo docker run --name client_prod -d -p 3000:3000 --link alias_api:api -v /chemin/vers/le/répertoire:/client-interface sicenlr/client-interface ./prod-launcher
```

