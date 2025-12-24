##  STEP-1 

```
docker run --gpus all --memory="16g" --shm-size="16g" -dit --name training_container -v /media/dsal/621c5bf7-05a4-4355-9891-81704f61f8bd/home:/root/common_files deepsightailabs/rpi_image:yolo_train_0.2
```

##  STEP-2

```
docker exec -it training_container bash
```

##  STEP-3 

```
conda activate yolo
```