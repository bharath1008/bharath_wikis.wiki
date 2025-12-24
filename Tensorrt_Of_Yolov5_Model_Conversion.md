# Yolov5 Model conversion To Tensorrt and deployment on Triton

1. Install pytorch container
```
docker run --gpus=all --name pytorch --shm-size=18g -dt --runtime=nvidia  nvcr.io/nvidia/pytorch:23.05-py3
```
1. Clone yolov5 and install dependency 
```
docker exec -it pytorch bash
git clone https://github.com/ultralytics/yolov5.git 
cd yolov5
git checkout 459dd49c02afb6d252a1e20b2e56fd1c2dd1acd9
pip install -r requirements.txt
```

1. convert model into into .engine file. [Official documents](https://docs.ultralytics.com/yolov5/tutorials/model_export/)
```
python export.py --weights yolov5s.pt --include engine --imgsz 320 --device 0 --verbose --workspace 16
# Rename .engine to .plan
mv yolov5s.engine model.plan
exit
```

if Getting this error then 
```
Traceback (most recent call last):
  File "/workspace/yolov5/export.py", line 71, in <module>
    from models.yolo import ClassificationModel, Detect, DetectionModel, SegmentationModel
  File "/workspace/yolov5/models/yolo.py", line 24, in <module>
    from models.common import *  # noqa
  File "/workspace/yolov5/models/common.py", line 28, in <module>
    from utils.dataloaders import exif_transpose, letterbox
  File "/workspace/yolov5/utils/dataloaders.py", line 31, in <module>
    from utils.augmentations import (Albumentations, augment_hsv, classify_albumentations, classify_transforms, copy_paste,
  File "/workspace/yolov5/utils/augmentations.py", line 15, in <module>
    from utils.general import LOGGER, check_version, colorstr, resample_segments, segment2box, xywhn2xyxy
  File "/workspace/yolov5/utils/general.py", line 38, in <module>
    from ultralytics.yolo.utils.checks import check_requirements
ModuleNotFoundError: No module named 'ultralytics.yolo'
```
Solution 
```
# Some version of ultralytics don't have yolo module so for that change this line in utils/general.py
-from ultralytics.yolo.utils.checks import check_requirements
+from ultralytics.utils.checks import check_requirements
# END 

```

3. Copy this .plan to host folder
```
cd 
docker cp pytorch:/workspace/yolov5/model.plan . 
```

4. Create model directory 
```
mkdir -p models/yolov5/1/
cp model.plan models/yolov5/1/
```

5. Create pbtxt file for this model
```
cat <<EOF >  models/yolov5/config.pbtxt
backend: "tensorrt"
name: "yolov5"
EOF
```

6. Creating a trition server and running the model
```
docker run --rm --runtime=nvidia --shm-size=14g --ulimit memlock=-1 --ulimit stack=67108864 --gpus=all  -p8000:8000 -p8001:8001 -p8002:8002 -v $HOME/models:/models nvcr.io/nvidia/tritonserver:23.05-py3 tritonserver --model-repository=/models --log-verbose=3
```

For multiple models in model repository 
```
#create folders
mkdir model1/1/
mkdir model2/1/
mkdir model3/1/
```
Now in folders copy the .plan weight file make sure the name of the weight file is **model.plan** only 

## [wiki_for_kubernetes](https://github.com/DeepSightAILabs/rpi-kubernets/blob/main/readme.MD)

### To change or update the weight file in kubernetes

open a new terminal 
```
cd /mnt/
#kubernetes name space eg(k8s) it can be different based on namespace u have created default is k8s
cd k8s/models/
# name of the model folder you have create either person, ppe, vehicle or model1, model2, model3
cd person/1/
sudo rm -rf model.plan
sudo cp /home/Downloads/model.plan ./
```

## Note: make sure all the models named is model.plan else it will not be loaded in triton server
