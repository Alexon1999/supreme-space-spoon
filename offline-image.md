
## Utiliser l'image sur VM en mode offline

nos images docker sont construite en se basant sur l'architecture CPU x86_64 (aussi appelé amd64). il fonctionnera uniquement sur des machines amd64.

> vérifier votre architecture CPU avec cette commande : `uname -m`

### 1. Exporter l'image depuis la machine avec connexion internet

exemple avec l'image docker taurus-agent et vous pouvez faire la même chose avec jenkins-master
```sh
# Exporter l'image Docker en tant que fichier tar
docker save taurus-agent:v1.0.0 -o taurus-agent-v1.0.0.tar

# Optionnel: compresser pour réduire la taille
gzip taurus-agent-v1.0.0.tar
```

### 2. Transférer le fichier vers la VM offline

Via USB, réseau local, FTP, SCP ou autre méthode de transfert

### 3. Importer l'image sur la VM offline

```sh
# Si le fichier est compressé
gunzip taurus-agent-v1.0.0.tar.gz

# Charger l'image dans Docker
docker load -i taurus-agent-v1.0.0.tar

# Vérifier que l'image est bien chargée
docker images | grep taurus-agent
```

### 4. Lancer le conteneur sur la VM offline

voir le Readme.md associé à votre image docker pour lancer l'image docker.


### Notes importantes pour l'utilisation offline :
- Si vous avez des Jenkins Master et Slave, Assurez-vous que la VM offline Slave peut accéder au Jenkins Master via le réseau.