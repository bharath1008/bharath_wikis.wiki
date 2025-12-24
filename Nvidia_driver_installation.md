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

![image](https://github.com/user-attachments/assets/5a5b303c-68cb-4c61-a61a-d9bd04eaf3bc)


9. install nvidia cuda tool kit
```
sudo apt install nvidia-cuda-toolkit -y
```

10. check for cuda tool kit installation 
```
nvcc --version
```
![image](https://github.com/user-attachments/assets/de254f8a-5c0a-47f9-a508-b5e6ac3a8074)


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
![image](https://github.com/user-attachments/assets/f5c6c7dd-764d-4f6d-a5c4-ccf59a088152)

2. checking th `nvcc --version` inside the container
```
sudo docker run -it --gpus all nvidia/cuda:12.2.2-devel-ubuntu20.04 nvcc --version
```
![image](https://github.com/user-attachments/assets/459f07c0-4025-44c0-8dba-49a3a0c4c120)



------------------------------------------------------------------------------------------
<img width="816" height="441" alt="image" src="https://github.com/user-attachments/assets/81d193a7-f090-4f8d-9917-cc796c19caf1" />


  
