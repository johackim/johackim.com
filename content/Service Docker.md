---
datePublished: 2021-05-17T17:32
dateUpdated: 2021-05-17T17:32
permalink: service-docker
publish: true
rss: true
aliases: [Docker service]
---

Pour déployer des conteneurs dans un cluster [[Docker Swarm]], il faut créer des **services Docker**.

Les services permettent de définir un état souhaité pour une application que Docker Swarm prendra soin de gérer tout seul.

Si un conteneur d'un service s'arrête, il sera automatiquement relancer.

Il existe deux types de services :

- Les **services répliqués** ; vous spécifiez le nombre de réplicas que vous souhaitez, et ils seront attribués aux nœuds disponibles.

- Les **services globaux** ; un seul réplica sera attribué sur chaque noeud.

Le mode de réplication par défaut d'un service est répliqué. Pour déployer un service global, vous devez passer l'indicateur `--mode global` à la commande `docker service create`.

Pour créer un service, il suffit d'exécuter la commande suivante :

```bash
docker service create -p published=2368,target=2368,mode=host ghost
```

Vous pouvez accéder à votre application Ghost à l'adresse : http://localhost:2368

## Mettre à jour un service

```bash
docker service update --force --image ghost:5 ghost
```

## Stopper un service

```bash
docker service scale ghost=0
```

## Ajouter/modifier une variable d'environnement

```bash
docker service update --env-add NOM_DE_LA_VARIABLE=nouvelle_valeur nom_du_service
```

## Désactiver le healtcheck d'un service en cours d'exécution

```bash
docker service update --no-healthcheck <service>
```

## Voir les labels d'un service

```bash
docker service inspect --format '{{json .Spec.Labels}}' <service>
```

## Voir les envs d'un service

```bash
docker service inspect --format '{{join .Spec.TaskTemplate.ContainerSpec.Env "\n"}}' <service>
```