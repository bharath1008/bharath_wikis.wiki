##  STEP-1

```
docker exec-it cluster_container bash
```
Activate the cluster environment, inside the container

```
conda activate cluster
```
##  STEP-2 

## Copy the images to the cluster_container 
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/30907c9e-b671-4591-8816-46f46fbc25c6" />

## STEP-3 

```
python3 ~/Dataset/Dataset-creation/scripts/clustering.py .
```
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ceba6821-49a2-46c0-bf43-5c4785e8ce10" />

## STEP-4

```
nano ~/Dataset/Dataset-creation/scripts/script.conf 
```
<img width="1000" alt="clu" src="https://github.com/user-attachments/assets/eb92c928-fc2b-4c17-a802-3798b409aef8" />

## STEP-5

```
python3 ~/Dataset/Dataset-creation/scripts/random_image.py
```