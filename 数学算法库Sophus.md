## 1.下载Sophus算法包
```
https://github.com/strasdat/Sophus/tree/1.22.10
```
## 2.解压 livox_ros_driver2.zip 到 src 目录
unzip -o Sophus.zip -d ~/nz-ros-project

## 3.进入目录
```
cd ~/nz-ros-project/Sophus
mkdir -p build
cd build
```
## 4.
```
cmake ..
make
sudo make install
```