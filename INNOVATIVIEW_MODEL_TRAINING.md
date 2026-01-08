Step 1: 
Download the training.pem file. Given below link

https://drive.google.com/file/d/1ezFXu57eEney9A0OsoLPWbTLSjKzYCUt/view?usp=sharing

<img width="694" height="162" alt="20260108" src="https://github.com/user-attachments/assets/da7edb79-48c2-4a40-b0d4-f93ad846933e" />


Download the training.pem file before proceeding


step 2:
```
ssh ubuntu@3.111.137.187 -i training.pem
```
<img width="681" height="425" alt="20260107_02" src="https://github.com/user-attachments/assets/424854a3-d367-4a16-9c92-4cf3c184a62e" />


step 3:
```
chmod 600 training.pem
```
<img width="667" height="233" alt="20260107" src="https://github.com/user-attachments/assets/fb289a8b-ab28-441f-a6fc-7d4d977832d5" />

step 4:
```
conda activate train
```
step 5:
   
HERE WE HAVE TO COPY FOLDER TO INNOVATIVIEW SERVER AND ADD YOUR PWD HERE

Remember where the training.pem file is. Then you can paste the command

```
sudo scp -i training.pem -r mohan.zip  ubuntu@3.111.137.187:/home/
```
<img width="1802" height="140" alt="20260107_03" src="https://github.com/user-attachments/assets/4509c6d2-2ce2-4ae7-881d-c15d8907d389" />

step 6:

* **after this , you have to create .yaml file by** 

        nano trunk.yaml


* **now you have to copy the below data and paste it in file.yaml and make changes according to you're object detection classes**
```
train: /home/ubuntu/innovatiview/trunk/data_02/images/train  # train images (relative to 'path') 128 images
val: /home/ubuntu/innovatiview/trunk/data_02/images/val  # val images (relative to 'path') 128 images

# Classes
nc: 4 # number of classes
names: ['open_trunk', 'closed_trunk', 'tamper', 'partially_visible']  # class names
```

step 7:

WE NEED TO UPDATE THE .yaml FILE BEFORE RUNNING THE COMMAND

```
python3 train.py --img 320 --batch 32 --epochs 1200 --data data/trunk.yaml --weights yolov5s.pt --cfg models/yolov5s.yaml --hyp data/hyps/hyp.scratch-low.yaml --device 0
```

* **your result will be saved in folder and shows path of it.**




* **`python3 detect.py`This part runs the detect.py script using Python 3. The detect.py script is part of the YOLOv5 repository and is used for performing object detection on images or videos.**


* **`--img 320`This specifies the input image size. The images will be resized to 320x320 pixels before being processed by the model. Reducing the image size can increase the detection speed but may affect accuracy.**


* **`--weights (file_path)/last.xml`This specifies the path to the weights file to be used for detection. In this case, it is pointing to last.pt within the directory runs/train/exp14/weights/. This file contains the trained model weights.**


* **`--source (testing video or images file_path)`This specifies the source of the input data. Here, the source is a video file located at /mnt/air_port/Runway RIGHT 1 min.mov. The backslashes (\) are used to escape spaces in the file path.**

* **`--data data/file.yaml` This YAML file contains the number of classes and their names.**

