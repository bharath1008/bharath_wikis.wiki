Step:-1  **Separate the Labels which are wrongly labelled**
```
mkdir -p change_labels
grep -rl "^3 " labels --include="*.txt" | xargs -I {} mv "{}" change_labels/

```
Step:-2
```
git clone https://github.com/DeepSightAILabs/Dataset.git
```

Step:-3  **Conda Setup**

1. installing miniconds
```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
```

2. activating miniconda
```
source ~/miniconda3/bin/activate
```

3. initialising the conda
```
conda init --all
```
```
source ~/.bashrc
```

4. deactivating the conda by default
```
conda config --set auto_activate_base false
```

5. Activating the conda environment
```
conda activate base
```

Step:-4 

```
python3 ~/Dataset/Dataset-cleaning/label_changer.py --source labels/ --destination new_labels/   --cls_dict 4:5
```

<img width="1448" height="110" alt="image" src="https://github.com/user-attachments/assets/a653c6be-d942-40ba-ba65-bd72514f7d48" />
