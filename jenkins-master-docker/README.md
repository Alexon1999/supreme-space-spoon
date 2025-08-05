# Jenkins Master Docker

Jenkins Master est le maître qui organise les jobs. il va être l'orchestrateur. on peut configurer les machines esclaves sur la quelle lancer nos jobs.

## créer jenkins home directory
sauver les jobs, plugins, utilisatuers, configurations même si le conteneur est effacé

Exécuter les commandes suivantes sur la machine hôte :
```sh
mkdir -p /var/jenkins_master
```

Sur la machine hôte, donner les permissions à Jenkins User (UID 1000 par défaut) :
```sh
sudo chown -R 1000:1000 /var/jenkins_master
```


## Installer les plugins 

### Installation automatique
Mettez les noms des plugins à installer sur plugins.txt avant de créer l'image docker

vous pouvez également télécharger les plugins et le mettre le dossier plugins/

wget -O /workspaces/codespaces-blank/jenkins-master-docker/plugins/git.hpi https://updates.jenkins.io/latest/git.hpi

## Construire l'image :

se déplacer au même niveau que Dockerfile

ex: pour construire l'image avec un tag v1.0.0
```sh
docker build -t jenkins-master:v1.0.0 .
```

Lancer le conteneur :
```sh
docker run -d \
  -p 8080:8080 \
  -p 50000:50000 \
  -v /var/jenkins_master:/var/jenkins_home \
  --restart=on-failure \
  --name jenkins-master \
  jenkins-master-docker:v1.0.0
```

Vous pouvez visiter 8080 pour accèder Jenkins Master

trouver le mot de passe admin :
```sh
docker exec jenkins-master cat /var/jenkins_home/secrets/initialAdminPassword
```

### Vérifier le statut du conteneur
```sh
docker ps
docker logs jenkins-master
```


## Note Important

### VM offline

- **conserver jenkins home qui conteient les plugins, configurations**
Si vous voulez conserver ces configs, les plugins etc .. et utiliser ce jenkins home en mode offline ailleurs, il faudra le packager et envoyer vers la VM concerné :

```sh
# Créer l'archive du répertoire Jenkins Home
tar -czvf jenkins_home_master.tar.gz /var/jenkins_master
```

- **Restaurer Jenkins Home sur la VM offline :**

```sh
sudo tar -xzvf jenkins_home_master.tar.gz -C /tmp
sudo mv /tmp/var/jenkins_master /var/

# Vérifier que les fichiers sont bien restaurés
ls -la /var/jenkins_master

# Ajuster les permissions si nécessaire
sudo chown -R 1000:1000 /var/jenkins_master
sudo chmod -R 755 /var/jenkins_master
```

- **ouvrir les ports**
ouvrir les ports 8080 (jenkins web) et 50000 (connecteur d'agent)

- **puis mettre l'image en tar.gz dans la VM et lancer le conteneur**
Suivre les procédures écrits dans **offline-image.md**