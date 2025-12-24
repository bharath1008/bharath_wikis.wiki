**Running Container**

```
docker run --gpus all -dit --name ubuntu-cudnn-devel nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04 bash
```

Installing Dependenceis

```

apt-get update
apt-get install -y \
    libjpeg-dev \
    zlib1g-dev \
    libpng-dev \
    libtiff-dev \
    libfreetype6-dev \
    liblcms2-dev \
    libwebp-dev \
    libopenjp2-7-dev \
    libharfbuzz-dev \
    libfribidi-dev \
    build-essential \
    python3-dev
apt update && apt install -y \
    libgl1 \
    libglib2.0-0 \
    ffmpeg \
    python3-dev \
    Build-essential

apt update
apt install -y software-properties-common
add-apt-repository ppa:deadsnakes/ppa
apt update

apt install -y python3.8 python3.8-venv

pip install --upgrade pip
```