step 1
```
ssh ubuntu@3.111.137.187 -i training.pem
```
<img width="681" height="425" alt="20260107_02" src="https://github.com/user-attachments/assets/424854a3-d367-4a16-9c92-4cf3c184a62e" />

step 2
```
chmod 600 training.pem
```
<img width="667" height="233" alt="20260107" src="https://github.com/user-attachments/assets/fb289a8b-ab28-441f-a6fc-7d4d977832d5" />

step 3
```
conda activate train
```
step 4   
COPY FOLDER TO INNOVATIVIEW SERVER AND ADD YOUR PWD

Remember where the training.pem file is. Then you can paste the command

```
sudo scp -i training.pem -r mohan.zip  ubuntu@3.111.137.187:/home/
```
<img width="1802" height="140" alt="20260107_03" src="https://github.com/user-attachments/assets/4509c6d2-2ce2-4ae7-881d-c15d8907d389" />

