## 1.创建项目目录
```
mkdir -p ~/ros-project/ros2_ws/src
```

## 2.解压 livox_ros_driver2.zip 到 src 目录
```
unzip -o livox_ros_driver2.zip -d ~/ros-project/ros2_ws/src
```

## 3.生成配置文件
```
cp ~/ros-project/ros2_ws/src/livox_ros_driver2/package_ROS2.xml ~/ros-project/ros2_ws/src/livox_ros_driver2/package.xml
```

## 4.workspace 路径
```
cd ~/nz-ros-project/ros2_ws
```

## 5.构建 workspace
```
catkin_make
```

# source 安装文件
```
source devel/setup.bash
```

# 写入 ~/.bashrc，避免重复
```
echo "source  ~/ros-project/ros2_ws/devel/setup.bash" >> ~/.bashrc
```
