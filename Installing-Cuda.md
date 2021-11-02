For installing Cuda for the Ubuntu 18.04 on my laptop running with nvidia GTX 1060 Gmax

```bash
 distribution=$(. /etc/os-release;echo $ID$VERSION_ID | sed -e 's/\.//g')
    6  wget https://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64/cuda-$distribution.pin
    7  sudo mv cuda-$distribution.pin /etc/apt/preferences.d/cuda-repository-pin-600
    8  sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64/7fa2af80.pub
    9  echo "deb http://developer.download.nvidia.com/compute/cuda/repos/$distribution/x86_64 /" | sudo tee /etc/apt/sources.list.d/cuda.list
   10  sudo apt-get update
   11  sudo apt-get -y install cuda-drivers
   12  export PATH=/usr/local/cuda-11.5/bin${PATH:+:${PATH}}
   13  systemctl status nvidia-persistenced
   14  /lib/udev/rules.d/40-vm-hotadd.rules
   15  sudo cp /lib/udev/rules.d/40-vm-hotadd.rules /etc/udev/rules.d
   16  sudo sed -i 's/SUBSYSTEM!="memory",.*GOTO="memory_hotplug_end"/SUBSYSTEM=="*", GOTO="memory_hotplug_end"/' /etc/udev/rules.d/40-vm-hotadd.rules
   17  /usr/bin/nvidia-persistenced --verbose
   18  nvidia-smi
   19  deviceQuery
   20  nvidia-smi
   21  nvcc -V
   22  sudo apt install nvidia-cuda-toolkit
   23  cat /proc/driver/nvidia/version
   24  nvcc -V
```
