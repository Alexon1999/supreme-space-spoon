# Jenkins Slave Docker

jenkins slave est utilisé pour éxecuter les jobs. cet agent en l'occurence contient Python 3.11.2, taurus (bzt 1.16.45) et jmeter (5.6.3)

## Pre-requis
- configurer l'agent dans Jenkins Master (https://hub.docker.com/r/jenkins/inbound-agent)
- copier le secret et agent name


## Construire l'image :

se déplacer au même niveau que Dockerfile

ex: pour construire l'image avec un tag v1.0.0
```sh
docker build -t taurus-agent:v1.0.0 .
```

### VM diffèrent de Jenkins Master

Lancer le conteneur :

```sh
docker run -d --init \
    --name taurus-agent \
    taurus-agent:v1.0.0 \
    -url http://<ip or host>:8080 \
    -secret <secret-from-jenkins>  \
    -name <agent-name>
```

Tester la connectivité :

```sh
docker run -it ubuntu bash
# Puis, dans le conteneur :
apt update && apt install -y curl
# url de jenkins master
curl https://supreme-space-spoon-grx9759v4gx294r-8080.app.github.dev
```

### VM similaire à Jenkins Master

Lancer le conteneur

ex:
```sh
docker create network jenkins
docker network connect jenkins jenkins-master
docker run -d --init \
    --name taurus-agent \
    --network jenkins taurus-agent:v1.0.0 -url http://jenkins-master:8080 \
    -secret d5e37381725806c7f89c3b04f0ef293ba129d51d2f924c6280b13b7d7a0d6102 \
    -name taurus-agent
```

```sh
# Pour une VM différente du Jenkins Master
docker run -d --init \
    --name taurus-agent \
    taurus-agent:v1.0.0 \
    -url http://<jenkins-master-ip>:8080 \
    -secret <secret-from-jenkins> \
    -name <agent-name>
```

### Vérifier le statut du conteneur
```sh
docker ps
docker logs taurus-agent
```