##  STEP-1 

```
docker run --gpus all --memory="16g" --shm-size="16g" -dit --name openvino_container -v /media/dsal/621c5bf7-05a4-4355-9891-81704f61f8bd/home:/root/common_files deepsightailabs/rpi_image:openvino_container
```

##  STEP-2

```
docker exec -it openvino_container bash
```

Model convertion

```
   python3 /home/yolov5/export.py --img 320 --weights last.pt --include pb
```

```
   python3 mo_tf.py --input_model last.pb --output_dir . 
```

```
 docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.bin .

 docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.xml .

 docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.mapping .
```