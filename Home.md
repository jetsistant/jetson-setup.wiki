## Setting up a Development Environment on Jetson Nano

### SD Card
Use the JetPack 4.2.1 SD card image from [here](https://developer.nvidia.com/embedded/jetpack). Boot,
then run initial setup.

### Install Mate Desktop
```
sudo apt update
sudo apt upgrade
sudo apt install tasksel
sudo tasksel install ubuntu-mate-desktop
```
Reboot, or log in again. In Mate Tweak, choose the compositor of your choice (e.g. Marco).

### Optional: Mac Keyboard
Set Keyboard to German Macintosh nodeadkeys.

In `/boot/extlinux/extlinux.conf`, in the `APPEND` line, add `hid_apple.iso_layout=0 hid_apple.fnmode=2`. Reboot.

### PyCharm
Download [here](https://www.jetbrains.com/pycharm/download/).

In the meantime, install Java: `sudo apt install openjdk-11-jre`

Unpack PyCharm to ~/Applications, then create a launcher.

### Install TensorFlow
```
sudo apt-get install libhdf5-serial-dev hdf5-tools libhdf5-dev zlib1g-dev zip libjpeg8-dev python3-pip
# In case you're running this on Docker, make sure pkg-config is installed:
which pkg-config
# grab a coffee while running this: 
pip3 install -U numpy grpcio absl-py py-cpuinfo psutil portpicker six mock requests gast h5py astor termcolor protobuf keras-applications keras-preprocessing wrapt google-pasta
pip3 install --pre --no-cache-dir --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v42 tensorflow-gpu
```

### Install PyCuda
Must be built from source. Download [here](https://pypi.org/project/pycuda/#files).

Make sure `nvcc` is in your `PATH`. If it's not, add this to `~/.bashrc`: `export PATH=/usr/local/cuda/bin:${PATH}`, then open new terminal.

Unpack PyCuda, enter dir.
```
python3 configure.py --cuda-root=/usr/local/cuda
make
sudo make install
```

### Run TensorRT Samples
For some Python samples, the onnx module needs to be built:
```
sudo apt install cmake protobuf-compiler libprotobuf-dev
pip3 install wget onnx
```
The yolov3_onnx sample needs Python 2, which means you'd need to build two versions of onnx,
so we'll ignore this sample.

Python sample:
```
cp /usr/src/tensorrt ~/
cd ~/tensorrt/samples/python/end_to_end_tensorflow_mnist
mkdir models
python3 model.py # trainings a model -- on the Nano! ;)
/usr/lib/python3.6/dist-packages/uff/bin/convert_to_uff.py models/lenet5.pb
python3 sample.py

```

C++ sample:
```
cd ~/tensorrt/samples/sampleGoogleNet
make
cd ../../bin
./sample_googlenet
```

### Set System Library Path

Make sure locally built `*.so` files installed in `/usr/local/lib/` are found:
```
echo "/usr/local/lib" > sudo tee /etc/ld.so.conf.d/local.conf
sudo ldconfig
```