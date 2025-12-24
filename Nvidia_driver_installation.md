[text](url)### **Nvidia Driver Update Guideline for Ubuntu**

1. make `WaylandEnable=false`
```
nano /etc/gdm3/custom.conf
```
<img width="635" height="327" alt="image" src="https://github.com/user-attachments/assets/dcb8b99c-fea3-4517-baf8-70c3daeb843b" />


2. check for `nouveau` drivers
```
lsmod | grep nouveau
```
*if any nouveau drivers are find execute the below command, otherwise not needed
```
cat /etc/modprobe.d/blacklist-nvidia-nouveau.conf
```
```
blacklist nouveau
options nouveau modeset=0
```

3. command to update kernel 
```
sudo update-initramfs -u
```

4. reboot the device
```
sudo reboot
```


## Removing previous versions of Nvidia drivers
5. Removing the previous nvidia driver versions and data.
```
sudo apt remove nvidia-*                                       
```

```
sudo apt purge -y nvidia*
```

```
sudo apt autoremove
```

```
sudo apt autoclean
```

## 6. Nvidia driver installation 
*any one of the below commands is enough

(i) auto installing 
```
sudo ubuntu-drivers autoinstall
```

(ii) installing specific version 
```
sudo apt install nvidia-driver-535
```

7. reboot the system
```
reboot
```

8. check for driver installation
```
nvidia-smi
```

<img width="1009" height="509" alt="image" src="https://github.com/user-attachments/assets/7ee37be4-a454-4f23-81ea-d1fdf2c3c1b0" />



9. install nvidia cuda tool kit
```
sudo apt install nvidia-cuda-toolkit -y
```

10. check for cuda tool kit installation 
```
nvcc --version
```
<img width="581" height="151" alt="image" src="https://github.com/user-attachments/assets/6559faab-2b7a-44d7-a654-448582f2129d" />



11. install nvidia container tool kit
*refr : https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html


```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

```
sudo apt-get update
```


```
sudo apt-get install -y nvidia-container-toolkit
```

```
sudo nvidia-ctk runtime configure --runtime=docker
```

```
sudo systemctl restart docker
```

```
sudo apt full-upgrade -y
```

## check the nvidia container tool kit installation by running gpu containers : 
1. checking `nvidia-smi` inside the container
```
sudo docker run -it --gpus all nvidia/cuda:12.2.2-devel-ubuntu20.04 nvidia-smi
```
<img width="1233" height="809" alt="image" src="https://github.com/user-attachments/assets/433d07d7-3202-4049-8a01-96ad06c09e18" />


2. checking th `nvcc --version` inside the container
```
sudo docker run -it --gpus all nvidia/cuda:12.2.2-devel-ubuntu20.04 nvcc --version
```
<img width="1226" height="514" alt="image" src="https://github.com/user-attachments/assets/a3d3ec74-6d1b-4f10-8323-4afa0e0c58a7" />




------------------------------------------------------------------------------------------
<img width="816" height="441" alt="image" src="https://github.com/user-attachments/assets/39318c5a-7aa2-462a-a3fb-b666ed36cbf2" />



  
