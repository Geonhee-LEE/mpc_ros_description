# mpc_ros_model 

## 概述

- 本仓库为 mpc_ros 仓库提供支持，用于控制多种机器人模型，例如差分驱动模型、阿克曼转向模型和全向移动模型。本项目集成了来自其他开源功能包的不同模型，因此您可以根据需要单独克隆这些参考项目。

## 依赖环境
``` sudo apt-get install ros-melodic-hector-gazebo-plugins ros-melodic-ackermann-steering-controller ros-melodic-rqt-robot-steering```

## 启动模型
### 差分驱动模型

```roslaunch mpc_ros_description differential_model.launch```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ef45e537-291a-4fee-80bd-acacb4118c13/Screenshot_from_2021-02-08_13-16-13.png](./assets/diff_model.gif)

### 阿克曼模型

```roslaunch mpc_ros_description ackermann_model.launch```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ef45e537-291a-4fee-80bd-acacb4118c13/Screenshot_from_2021-02-08_13-16-13.png](./assets/ackermann_model.gif)

### 自行车模型
```roslaunch mpc_ros_description bicycle_model.launch```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fd751637-0aae-49da-ad90-e07a13ad4369/bicycle.gif](./assets/bicycle_model.gif)

### 全向移动模型
```roslaunch mpc_ros_description holonomic_model.launch```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5fddeff9-52f5-4a36-a245-4fdb19538759/Untitled.png](./assets/holonomic_model.gif)


### 通过启动参数选择模型

```roslaunch mpc_ros_description models.launch```


## 参考资料

- [serving_bot](https://github.com/CzJaewan/servingbot)
- [differential_drive](http://wiki.ros.org/differential_drive)
- [steer_drive_controller](http://wiki.ros.org/steer_drive_controller)
- [steer_drive_ros](http://wiki.ros.org/steer_drive_ros)
- [hector_gazebo_plugins](http://wiki.ros.org/hector_gazebo_plugins)

