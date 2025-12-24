step:-1

```
sudo docker run -dit --gpus all --shm-size=16g --name inferencing_container  deepsightailabs/rpi_image:yolov5_inference_0.1
```

Step:-2

```
docker exec -it inferencing_container bash
```

Step:-3

```
conda activate infer
```