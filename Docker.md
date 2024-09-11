# Prune unused data
https://docs.docker.com/engine/manage-resources/pruning/

```
docker system prune -a -f --volumes
```

Images

```
docker image prune -a
```

Containers
```
docker container prune
```