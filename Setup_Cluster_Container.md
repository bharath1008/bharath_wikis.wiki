
##  STEP-1 

```
docker pull deepsightailabs/rpi_image:cluster
```

##  STEP-2

```
docker run -dit --gpus all --shm-size=16g --name clustering_container deepsightailabs/rpi_image:cluster
```

##  STEP-3 

```
docker exec-it cluster_container bash
```