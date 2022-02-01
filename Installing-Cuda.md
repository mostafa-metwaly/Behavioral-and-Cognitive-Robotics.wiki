## Installing Cuda for the Ubuntu 18.04 on my laptop running with nvidia GTX 1060 Gmax
### choose the appropiate CUDA version and install deb(loacl) and it will download the suitable driver with it [ link](https://developer.nvidia.com/cuda-11.2.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=deblocal)
### Installing Cuda Drivers via package manager installation  [installation source](https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html)
```bash
 distribution=$(. /etc/os-release;echo $ID$VERSION_ID | sed -e 's/\.//g')
 wget https://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64/cuda-$distribution.pin
 sudo mv cuda-$distribution.pin /etc/apt/preferences.d/cuda-repository-pin-600
 sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64/7fa2af80.pub
 echo "deb http://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64 /" | sudo tee 
 /etc/apt/sources.list.d/cuda.list
 sudo apt-get update
 sudo apt-get -y install cuda-drivers
```

### Installation of Post installation actions  [source](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#post-installation-actions)
```bash
 export PATH=/usr/local/cuda-11.5/bin${PATH:+:${PATH}}
 systemctl status nvidia-persistenced
 /lib/udev/rules.d/40-vm-hotadd.rules
 sudo cp /lib/udev/rules.d/40-vm-hotadd.rules /etc/udev/rules.d
 sudo sed -i 's/SUBSYSTEM!="memory",.*GOTO="memory_hotplug_end"/SUBSYSTEM=="*", GOTO="memory_hotplug_end"/' /etc/udev/rules.d/40-vm- hotadd.rules
```
Requires system restart to work

### checking the installation:
```bash
 /usr/bin/nvidia-persistenced --verbose
 nvcc -V
 deviceQuery
```
```bash
$  nvidia-smi

+-----------------------------------------------------------------------------+
| NVIDIA-SMI 495.29.05    Driver Version: 495.29.05    CUDA Version: 11.5     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA GeForce ...  On   | 00000000:01:00.0 Off |                  N/A |
| N/A   55C    P5     8W /  N/A |    377MiB /  6078MiB |      2%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
```
Its always recommended installing the Cuda toolkit for yous specific model using this [installation](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=18.04&target_type=deb_local)

### Installing nvidia cuda toolkit:  [source](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
```bash 
 sudo apt install nvidia-cuda-toolkit
 cat /proc/driver/nvidia/version
 nvcc -V
```

Enable persistance mode:
```bash
nvidia-smi -i <target gpu> -pm ENABLED
```

NOw my CUDA Version: 11.5, 
Driver Version: 495.29.05

# We have to install the driver inside the docker container as well:

```bash
apt-get install nvidia-driver-495
```