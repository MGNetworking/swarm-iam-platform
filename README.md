# Keycloak / PostgresSQL

* [Information projet](#Information projet)
* [Vérification](#Vérification)
  * [Lancement](#Lancement)
  * [Sauvegarde](#Sauvegarde)
  * [Restauration](#Restauration)
* [Accès_PostgreSQL](#Accès_PostgreSQL)
* [Accès_Keycloak](#Accès_Keycloak)
* [Documentation](#Documentation)

## Information projet

Avant tout quelque étape sont à exécuter avant le lancement du projet. 
Les étapes à suivre sont décrite dans la partie [Vérification](#Vérification). 

__Le docker compose__  
Le docker compose permet la création des conteneur `postgre-db` et `keycloak`. 
Le conteneur `postgre-db` est lancé en 1er afin de garantir l'association avec le conteneur 
`keycloak`, qui doit posséder une base de données fix.
Dans le cas où, il ne posséderai pas une base de données fix, il prévut dans le mécanisme de 
création `keycloak` d'utiliser une base de données mémoire.
  
Au lancement du conteneur `postgres-db`, celui-ci lit les fichiers se trouve dans le repertoire 
`/docker-entrypoint-initdb.d` pour exécuter toutes les scripts possèdent l'extension `.sql`
dans l'ordre alphabétique. Les autres fichiers ne possédant pas cette extention seront ignorée.


__Les Scripts__
1. Le Script `init.sh`   
Il Permet, avant le lancement des services, de créer les volumes et leur arboressances
puis modifie les propriétaires et leur droits d'accès au volumes.
Après toutes ces modifications, il lance le docker compose en mode détaché puis lance la 
commande de log.


2. Le script `down.sh`  
Ce script permet d'arréter et de supprimer les conteneurs. Il supprime le volume data de postgres 
qui garantie la persistance de la base de données.


3. Le script `kc_sh_backup.sh`   
Ce script permet d'exécuter une sauvegarde du schéma et de ces objets `kc_sh` et de placé
cette sauvegarde dans le répertoire `/docker-entrypoint-initdb.d`. Ce répertoire permet d'exécuter
une série de script, dans l'ordre alphabétique au démarrage du conteneur `postgres-db`


4. Le script `db-save_kc.py` et `db-save_blog.py`  
Ces scripts font deux choses :
   * En 1er parti, créer un fichier au format dump puis, à partir de ce fichier , il créait une archive de 
    celui-ci et supprime le fichier dump de base.
   * En 2eme parti, il créer un ficier sql et le place dans le répertoire init. 
   Le répertoir `init` contient les scripts de lancement pour la génération des base de données. 

    Objectif:   
    Le fichier d'archive `.tar.gz` est utilser pour restauré la BD `kc_db` de manière complet 
    en cours d'exécution du conteneur keycloak.   
    Le fichier sql contient les données à jour pour un 1er lancement de conteneur.
    
    Cela permet de gérer deux cas de figure. La restauration rapide de BD via l'archive `.tar.gz` 
    par l'intermédiaire du script nommé `restore_kc.py` ou la création d'un conteneur 
    avec la base de données et le schéma actualisé.
    

5. Le script `restore_kc.py` et `restore_blog.py`
Le script `restore_kc.py` permet de restauré la base de données `kc_db`  de manière complet et le
script `restore_blog.py` permet de restauré la base de données `ghoverblog` de manière complet
A la fin de chaque script, une vérification de l'état du schéma cible est exécuté.


## Vérification

Voici la liste des étapes a réalisé: 
* Check du service docker 
* Check des conteneur docker en cours d'exécution
* Modification de l'accès au script `init.sh`

Puis lancement du scrpt `init.sh`

Check du service docker. Plusieurs commande permet de vérifier l'état du service.

```shell
sudo service docker status
```
Check des services docker en cours d'exécution
```shell
docker ps
```

### Lancement

Pour lancer l'exécution de ce projet, vous devez modifier les droits d'exécution du fichier `init.sh`.
Ce fichier est le script de lancement du projet.
Dans le cas de la 1er installation, le script permettra de créer les volumes `keycloak_home` et `postgres_home` 
avec les droits utilisateurs de la session avant le lancement.

Voici la commande à exécuter pour rendre ce fichier exécutable :

```shell
sudo chmod +x init.sh
sudo chmod +x down.sh
sudo chmod +x kc_sh_backup_RUNTIME.sh
```

* ### Sauvegarde
* 
Lancement du script de sauvegarde de la base de données `kc_db`
```shell
python3 db-save_kc.py 
```

### Restauration

Lancement du script de restauration de la base de données `kc_db`
```shell
python3 restore_kc.py 
```

## Accès_PostgreSQL

Accèder au serveur de base de données qui contient les bases de données suivant :
* `kc-db` la base de données de keycloak le nom du schémas et `kc_sh`.
* `ghoverblog` la base de données du site le nom du schémas et `ms_article`.

Le username : `max_admin`
Le password de connection : `<SUPPRIME>`  

L'accèder à la base de données postgres dans le conteneur `postgres-db`

```shell
docker exec -ti postgres-db bash
```

Puis dans le conteneur `postgres-db` accèder a la CLI `psql`
```shell
psql -U max_admin -d  kc_db
psql -U max_admin -d  ghoverblog
```

Petit appel des commandes d'accès CLI de postgres
```ps
psql -h [hôte] -p [port] -U [utilisateur] -d [base_de_données]
psql -h 192.168.1.30 -p 5400 -U max_admin -d ghoverblog
```


Lancement rapide du script de restauration de la base de données `ghoverblog`

```shell
python3 restore_blog.py
```
Lancement rapide du script de restauration de la base de données `kc_db` :
```shell
python3 restore_kc_db.py
```

Quelque commande CLI postgreSQL :
* `\l` liste des utilisateurs est leur propriétaire
* `\q` quitté la CLI `psql` de postgres


## Accès_Keycloak 

l'accès ADMIN `maxime`  
Le passeword ADMIN `IgGr488nzTMjkTo6WUPB`

### Documentation

1. Keycloak

* Information sur [keycloak](#https://hub.docker.com/r/jboss/keycloak) le gestionnaire d'authentification
* Les variables d'environment de base, voir le [docker hub](https://hub.docker.com/r/jboss/keycloak)
* Le dépôt Red hat de l'image basé sur
  Quarkus [RED HAT Quay.io](https://quay.io/repository/keycloak/keycloak/manifest/sha256:cee8a0b343993b699a3d3eeb90e0b1eca2fa19285a413200af9785db8b00dcd7)

2. PostgreSQL

* Tutoriel sur [postgres](#https://www.postgresqltutorial.com/)
* La documenation de ce projet , voir le [docker hub](https://hub.docker.com/_/postgres)
* La version de ce
  projet [postgres:15.2-bullseye](https://hub.docker.com/layers/library/postgres/15.2-bullseye/images/sha256-6b91d38a9c596fa4e6a1276f6f81810882d9f292a09f9cf2647c6a554c8b6d00?context=explore)