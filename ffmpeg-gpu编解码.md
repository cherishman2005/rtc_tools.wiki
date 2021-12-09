# ffmpeg+gpu编解码

如果docker容器部署，so版本要严格一致：
```
NVIDIA-SMI 440.64.00    Driver Version: 440.64.00    CUDA Version: 10.2 
```
![image](https://user-images.githubusercontent.com/17688273/138996218-2c0c0929-9692-49c8-b7b1-d5c151fdb7ce.png)



NVIDIA-Linux-x86_64-440.64.00.run


## cuda版本

下载并安装cuda驱动
```
wget https://developer.download.nvidia.com/compute/cuda/10.2/Prod/local_installers/cuda_10.2.89_440.33.01_linux.run
sudo sh cuda_10.2.89_440.33.01_linux.run
```

```
# cat /usr/local/cuda/version.txt 
CUDA Version 10.2.89
```