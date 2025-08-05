# Jenkins (Master et Slave)

## Répertoire de Travail

```sh
├── jenkins-master-docker/
│   ├── Dockerfile
│   ├── README.md
│   ├── scripts/
│   │   └── init.groovy
│   ├── plugins/
│   │   └── (tes plugins .hpi)
│   ├── plugins.txt
│   └── .dockerignore
└── jenkins-slave-docker/
    ├── taurus-agent/
```

jenkins-master-docker : contient le contenu pour installer jenkins en tant que master
jenkins-slave-docker : contient les agents jenkins (slaves) ex: taurus-agent

voir les readme.md de chaque dossier pour lancer les conteneurs.


## Utiliser l'image sur VM en mode offline

Suivre les procédures écrits dans **offline-image.md**.


## jenkins resources
https://github.com/jenkinsci/docker/blob/master/README.md

https://hub.docker.com/r/jenkins/jenkins

https://hub.docker.com/r/jenkins/inbound-agent/

