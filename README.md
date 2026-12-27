# 哨兵导航入门指南：基于 ROS 2 Jazzy 的仿真环境搭建

> 本公开版本使用 RM25 示例机器人。请在新目录中解压，避免残留旧模型。示例模型的云台关节与部分控制配置不同，云台控制和完整导航流程尚未验证。

本指南主要介绍哨兵机器人仿真环境的搭建过程，包括软件环境配置、源码编译、仿真启动以及导航系统的接入。

初次学习时，建议先从仿真环境入手，了解机器人模型、比赛场地以及 ROS 2 话题之间的关系。在确认仿真环境能够正常运行后，再进一步学习建图、定位与路径规划。

**对于初次接触哨兵导航的同学，完成前四节的内容即可。** 当 Gazebo 中能够正常显示 RMUC 2025 比赛场地和红方哨兵机器人，并且仿真时间持续更新时，说明仿真环境已经基本搭建完成。

前四节的操作不需要安装 Nav2，也不需要连接实车或申请战队 GitHub 仓库的访问权限。

## 1. 环境准备

### 1.1 软件环境

本指南采用以下软件环境进行仿真。

| 软件 | 版本 |
| --- | --- |
| Ubuntu | 24.04 |
| ROS 2 | Jazzy Desktop |
| Gazebo | Harmonic |
| Python | 3.12 |

使用 Windows 的同学也可以通过 WSL2 安装 Ubuntu 24.04。建议将工作区放在 Linux 用户的家目录下，后续操作均以此为例。

本文中的命令均在 Bash 环境下执行。如果当前使用的是 Zsh，可以先执行 `bash` 命令切换至 Bash 环境。

在开始之前，请按照官方文档完成 ROS 2 和 Gazebo 的安装。

- [ROS 2 Jazzy Desktop 安装指南](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [Gazebo Harmonic 安装指南](https://gazebosim.org/docs/harmonic/install_ubuntu/)

安装完成后，请保留 Gazebo 的 apt 软件源，后续编译仿真程序时还需要从该软件源安装相应的开发库。

### 1.2 检查安装结果

打开终端，执行以下命令，检查 ROS 2 和 Gazebo 的版本。

```bash
# 加载 ROS 2 的环境变量
source /opt/ros/jazzy/setup.bash

# 查看当前使用的 ROS 2 发行版
echo "$ROS_DISTRO"

# 查看已安装的 Gazebo Sim 版本
gz sim --versions
```

正常情况下，ROS 2 的发行版应为 `jazzy`，Gazebo Sim 的版本应为 `8.x`。

如果输出结果与上述版本不符，建议先检查软件安装情况和环境变量的配置，以免在后续编译过程中出现版本不兼容的问题。

### 1.3 安装编译工具及相关依赖

编译仿真程序还需要使用 Git、colcon、rosdep 等工具，以及 Gazebo 提供的部分开发库。

其中，colcon 主要用于编译 ROS 2 工作区，rosdep 则用于检查和安装各个功能包所需的系统依赖。

以下操作需要联网，并会对 Ubuntu 系统中的软件包及相关配置进行修改。安装前请检查终端列出的软件包及其依赖关系，确认无误后再继续。

```bash
# 更新本地软件包索引
sudo apt update

# 安装编译工具、Python 虚拟环境工具及 Gazebo 开发库
sudo apt install git python3-venv python3-colcon-common-extensions python3-rosdep libgz-msgs10-dev libgz-sim8-dev libgz-transport13-dev
```

安装完成后，执行以下命令，初始化 rosdep 并更新依赖索引。

```bash
# 检查 rosdep 的默认配置文件是否存在，仅在尚未初始化时执行初始化
test -f /etc/ros/rosdep/sources.list.d/20-default.list || sudo rosdep init

# 更新当前用户的 rosdep 依赖索引
rosdep update
```

如果此前已经初始化过 rosdep，第一条命令会自动跳过初始化过程。

## 2. 获取仿真源码及相关依赖

为了便于初次学习，本仓库已经整理了仿真和导航所需的源码，并保留了各项目对应的依赖版本。因此，下载本仓库后，无需再按照各项目原有的 README 执行 `vcs import` 命令。

仓库中的四个压缩包分别对应以下内容。

| 压缩包 | 主要内容 |
| --- | --- |
| `rmu_gazebo_simulator.tar.gz` | Gazebo 仿真环境、比赛场地及裁判系统 |
| `PIONEER_sentry_nav.tar.gz` | 哨兵机器人的建图、定位与导航程序 |
| `scnu_rm_deps.tar.gz` | 机器人模型描述、消息接口及 Gazebo 插件 |
| `sdformat_tools.tar.gz` | 生成和处理仿真模型所需的工具 |

本节只需要解压仿真程序及其相关依赖，导航程序将在第 5 节中单独配置。

### 2.1 下载仓库

在 Linux 用户的家目录下执行以下命令。

```bash
# 返回当前用户的家目录
cd ~

# 克隆仓库，--depth 1 表示仅获取最近一次提交，减少下载量
git clone --depth 1 https://github.com/Cyb3rBlad3/nav2_quickstart_guide.git

# 进入仓库目录
cd ~/nav2_quickstart_guide
```

### 2.2 检查文件完整性

考虑到部分仿真模型和场地资源的文件较大，建议在解压前检查压缩包的完整性，避免因文件损坏而影响后续编译。

```bash
# -c 表示根据 SHA256SUMS 文件中记录的校验值逐一检查文件
sha256sum -c SHA256SUMS
```

当四个压缩包的校验结果均为 `OK` 时，即可继续解压。如果某个文件未通过校验，请重新下载对应文件后再进行检查。

### 2.3 解压仿真程序及依赖

```bash
# 解压仿真工作区
# x 表示解压，z 表示使用 gzip，f 表示指定压缩包文件
tar xzf rmu_gazebo_simulator.tar.gz

# 进入仿真工作区
cd rmu_gazebo_simulator

# 创建存放依赖源码的目录，-p 表示目录已存在时不报错
mkdir -p deps

# 将两个依赖包解压至 deps 目录，-C 用于指定解压位置
tar xzf ../scnu_rm_deps.tar.gz -C deps
tar xzf ../sdformat_tools.tar.gz -C deps
```

解压完成后，仿真程序及其依赖便位于同一个工作区内，后续可以通过 colcon 统一编译。

> 如果此前已经解压过这些文件，请注意，重复解压可能会覆盖同名文件。若对源码进行过修改，请提前备份，或在新的目录中完成上述操作。

## 3. 编译仿真工作区

本节的操作主要用于首次搭建仿真环境。完成编译后，如果没有修改源码或更换依赖版本，后续启动仿真时可以直接从第 4 节开始。

以下操作均在上一步进入的 `rmu_gazebo_simulator` 工作区内进行。

### 3.1 配置 Python 虚拟环境

仿真程序在生成机器人模型时需要使用 `xmacro`。为了避免直接修改系统 Python 环境，这里使用 Python 虚拟环境单独安装该工具。

同时，由于 ROS 2 的部分 Python 软件包已经随系统安装，因此创建虚拟环境时需要保留对系统 Python 软件包的访问权限。

```bash
# 创建名为 .venv 的虚拟环境
# --system-site-packages 允许虚拟环境访问系统已安装的 Python 软件包
python3 -m venv --system-site-packages .venv

# 让 colcon 在搜索功能包时忽略虚拟环境目录
touch .venv/COLCON_IGNORE

# 在虚拟环境中安装指定版本的 xmacro
.venv/bin/pip install xmacro==1.2.1
```

安装完成后，还需要将虚拟环境中的 Python 软件包目录添加到 `PYTHONPATH`，使 ROS 2 在运行相关程序时能够找到 `xmacro`。

```bash
# 将虚拟环境的软件包目录添加至 Python 搜索路径，并保留原有路径
export PYTHONPATH="$PWD/.venv/lib/python3.12/site-packages${PYTHONPATH:+:$PYTHONPATH}"
```

这里使用的 `$PWD` 表示当前所在目录，因此需要在仿真工作区的根目录下执行该命令。

### 3.2 安装工作区依赖

使用 rosdep 检查仿真程序及其依赖源码中声明的系统依赖，并安装当前环境中缺少的软件包。

```bash
# 检查仿真源码和 deps 目录中的功能包，并安装缺少的系统依赖
rosdep install --from-paths rmu_gazebo_simulator deps --ignore-src --rosdistro jazzy --skip-keys 'gz-msgs10 gz-sim8 gz-transport13'
```

各参数的作用如下。

| 参数 | 作用 |
| --- | --- |
| `--from-paths` | 指定需要检查的源码目录 |
| `--ignore-src` | 跳过工作区中已经提供源码的功能包 |
| `--rosdistro jazzy` | 指定所使用的 ROS 2 发行版 |
| `--skip-keys` | 跳过指定的依赖项 |

这里跳过的三个 Gazebo 依赖已经在第 1 节中通过 apt 手动安装，因此无需再由 rosdep 处理。

执行过程中，rosdep 可能会调用系统的软件包管理工具安装新的依赖，请根据终端提示检查安装清单。

### 3.3 编译工作区

确认依赖安装完成后，执行以下命令编译仿真工作区。

```bash
# 编译仿真程序及其依赖，并采用 Release 模式进行编译优化
colcon build --base-paths rmu_gazebo_simulator deps --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

其中，主要参数的含义如下。

| 参数 | 作用 |
| --- | --- |
| `--base-paths` | 指定 colcon 搜索功能包的目录 |
| `--symlink-install` | 在允许的情况下使用符号链接安装文件，便于后续修改脚本和配置文件 |
| `--cmake-args` | 向 CMake 传递编译参数 |
| `-DCMAKE_BUILD_TYPE=Release` | 使用 Release 模式进行编译，开启相应的编译优化 |

编译所需的时间与计算机的处理器性能和可用内存有关。首次编译时可能需要等待一段时间。

编译结束后，检查终端最后几行的汇总信息。如果出现以下内容，且没有功能包编译失败，便可以继续启动仿真。

```text
9 packages finished
```

编译过程中可能会出现部分警告信息。可以先记录相关内容，并根据最终的编译结果判断是否需要进一步处理。

### 3.4 编译时内存不足的处理方法

如果编译过程中出现 `Killed` 等提示，可能是由于多个编译任务同时运行，导致系统可用内存不足。

此时可以适当降低编译的并行度，减少编译过程中对内存的占用。

```bash
# 将单个功能包的 CMake 并行编译任务数限制为 2
export CMAKE_BUILD_PARALLEL_LEVEL=2

# --executor sequential 表示按照依赖顺序逐个编译功能包
colcon build --base-paths rmu_gazebo_simulator deps --executor sequential --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

这种方式通常会延长编译时间，但可以降低同时编译多个功能包时的内存占用，适合可用内存较少的计算机或 WSL2 环境。

## 4. 启动仿真并检查运行状态

完成工作区编译后，就可以在 Gazebo 中加载比赛场地和哨兵机器人。

本节需要使用两个终端。终端 A 用于运行仿真程序，终端 B 用于查看 ROS 2 话题和仿真时间。

### 4.1 启动 Gazebo 仿真

打开终端 A，执行以下命令。

```bash
# 进入仿真工作区
cd ~/nav2_quickstart_guide/rmu_gazebo_simulator

# 加载 ROS 2 和当前工作区的环境变量
source /opt/ros/jazzy/setup.bash
source install/setup.bash

# 添加 xmacro 所在的 Python 软件包目录
export PYTHONPATH="$PWD/.venv/lib/python3.12/site-packages${PYTHONPATH:+:$PYTHONPATH}"

# 启动仿真程序，默认加载 RMUC 2025 比赛场地
ros2 launch rmu_gazebo_simulator bringup_sim.launch.py
```

由于每次新建终端时都需要重新加载相应的环境变量，因此，后续每次启动仿真时均可直接执行上述命令。

启动后请保持终端 A 处于运行状态，等待 Gazebo 完成场地和机器人模型的加载。

正常情况下，可以在 Gazebo 中看到 RMUC 2025 比赛场地以及红方哨兵机器人。此时尚未启动导航程序，也没有向机器人发送运动指令，因此机器人停留在初始位置属于正常现象。

如果 Gazebo 当前处于暂停状态，点击界面中的播放按钮即可开始仿真。

> 本节使用 `bringup_sim.launch.py` 启动完整的仿真环境。仓库中的 `gazebo.launch.py` 加载的是 2027 年的静态比赛场地，并未生成机器人，因此本节暂不使用该启动文件。

### 4.2 检查仿真时间

仅通过观察 Gazebo 中的机器人，较难判断仿真是否正在正常运行，尤其是在机器人保持静止的情况下。

在 ROS 2 中，仿真时间通过 `/clock` 话题发布。通过查看该话题中的时间变化，可以判断仿真是否正在运行。

保持终端 A 运行，另行打开终端 B，执行以下命令。

```bash
# 加载 ROS 2 环境
source /opt/ros/jazzy/setup.bash

# 持续查看 /clock 话题发布的仿真时间
ros2 topic echo /clock
```

正常情况下，终端会连续输出类似以下内容。

```yaml
clock:
  sec: 12
  nanosec: 100000000
---
clock:
  sec: 12
  nanosec: 200000000
---
clock:
  sec: 12
  nanosec: 300000000
---
```

其中，`sec` 表示秒，`nanosec` 表示不足一秒的纳秒部分。只要两者共同表示的时间持续增加，就说明仿真时间正在正常推进。

观察一段时间后，在终端 B 中按下 `Ctrl+C` 即可停止查看时钟消息。该操作不会影响终端 A 中正在运行的仿真程序。

### 4.3 查看机器人相关话题

除了仿真时间，还可以查看当前 ROS 2 环境中与机器人有关的话题，为后续学习传感器数据和导航系统做准备。

继续在终端 B 中执行以下命令。

```bash
# 列出当前 ROS 2 环境中的话题，并筛选以 /nav/ 开头的话题
ros2 topic list | grep '^/nav/'
```

其中，`ros2 topic list` 用于列出当前可发现的 ROS 2 话题，`grep '^/nav/'` 用于筛选 `/nav` 命名空间下的话题。

现阶段可以先了解这些话题的名称及其组织方式，具体的消息类型和数据内容可以在后续学习导航系统时进一步了解。

### 4.4 仿真结果检查

完成以上操作后，可以根据下表检查仿真环境的运行情况。

| 检查项目 | 正常情况下的表现 |
| --- | --- |
| 比赛场地 | Gazebo 能够正常显示 RMUC 2025 比赛场地 |
| 机器人模型 | 场地中能够看到红方哨兵机器人 |
| 仿真时间 | `/clock` 话题中的时间持续增加 |
| 机器人话题 | 能够查看 `/nav/` 命名空间下的相关话题 |

**当比赛场地和机器人模型正常显示，且仿真时间持续更新时，就完成了本次仿真环境的搭建。**

如果目前的学习目标只是熟悉仿真环境，可以暂时学习到这里。后续需要使用导航功能时，再继续阅读第 5 节。

### 4.5 常见问题

#### Gazebo 没有显示图形界面

使用 WSL2 时，如果 Gazebo 无法正常显示图形界面，可以先在终端 A 中按下 `Ctrl+C` 停止仿真，然后执行以下命令，以无图形界面的方式重新启动。

```bash
# headless:=true 表示关闭图形界面，仅运行仿真服务
ros2 launch rmu_gazebo_simulator bringup_sim.launch.py headless:=true
```

启动后，仍然可以通过终端 B 查看 `/clock` 和机器人相关话题，检查仿真程序是否正常运行。

这种方式适合检查仿真程序及相关节点的运行情况，但无法直接观察场地和机器人模型的显示效果。

#### `/clock` 话题没有输出

可以依次检查以下几项内容。

1. 查看终端 A 中是否存在启动失败或程序异常退出的报错信息。
2. 检查 Gazebo 是否处于暂停状态，若已暂停，点击播放按钮继续仿真。
3. 检查两个终端是否加载了正确的 ROS 2 环境。
4. 检查两个终端中的 `ROS_DOMAIN_ID` 是否一致。

可以分别在两个终端中执行以下命令，查看当前设置的 ROS 2 域编号。若终端 A 正在运行仿真，可在启动前检查，或在具有相同环境配置的新终端中查看。

```bash
# 查看当前终端设置的 ROS 2 域编号
echo "$ROS_DOMAIN_ID"
```

如果两个终端均未设置该环境变量，通常会使用默认的域编号 `0`。

#### 启动时提示找不到 `xmacro`

首先确认当前所在目录是否为仿真工作区的根目录，并检查第 3.1 节中的虚拟环境是否已经创建成功。

随后执行以下命令，重新设置 Python 软件包的搜索路径。

```bash
# 进入仿真工作区，确保 $PWD 指向正确的位置
cd ~/nav2_quickstart_guide/rmu_gazebo_simulator

# 重新添加虚拟环境中的 Python 软件包目录
export PYTHONPATH="$PWD/.venv/lib/python3.12/site-packages${PYTHONPATH:+:$PYTHONPATH}"
```

设置完成后，重新启动仿真程序。

## 5. 接入哨兵导航系统（选学）

在仿真环境能够正常运行的基础上，可以进一步接入哨兵导航系统，学习机器人如何利用传感器获取周围环境的信息，并完成建图、定位和路径规划等任务。

本仓库中的仿真程序和导航程序分别在两个独立的 ROS 2 工作区中进行编译和运行。仿真工作区负责提供比赛场地、机器人模型及相应的仿真数据，导航工作区则负责处理有关数据并运行导航算法。

由于两个工作区使用了部分相同的依赖，因此需要分别解压相关源码，并在不同的终端中加载各自的工作区环境，以免出现同名功能包重复发现或环境配置相互影响的情况。

### 5.1 解压导航工作区

保持终端 A 中的仿真程序正常运行，另外打开一个新的 Bash 终端。

在该终端中暂时不要加载仿真工作区的环境变量。

```bash
# 返回仓库根目录
cd ~/nav2_quickstart_guide

# 解压哨兵导航工作区
tar xzf PIONEER_sentry_nav.tar.gz

# 进入导航工作区
cd PIONEER_sentry_nav

# 在 src 目录下创建存放依赖源码的目录
mkdir -p src/deps

# 将导航程序所需的依赖解压至 src/deps
tar xzf ../scnu_rm_deps.tar.gz -C src/deps
tar xzf ../sdformat_tools.tar.gz -C src/deps
```

上述解压操作通常只需要在首次配置导航工作区时进行。如果已经修改过导航源码，请在重复解压前做好备份。

### 5.2 安装依赖并编译导航工作区

```bash
# 加载 ROS 2 环境
source /opt/ros/jazzy/setup.bash

# 检查 src 目录中的功能包，并安装缺少的系统依赖
# 跳过第 1 节中已经手动安装的三个 Gazebo 依赖
rosdep install --from-paths src --ignore-src --rosdistro jazzy --skip-keys 'gz-msgs10 gz-sim8 gz-transport13'

# 编译 src 目录中的功能包，使用符号链接安装并开启 Release 编译优化
colcon build --base-paths src --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

上述命令所使用的参数与第 3 节基本相同。由于导航工作区中的功能包及其依赖均位于 `src` 目录下，因此这里只需要指定该目录。

rosdep 在安装缺少的依赖时可能会修改系统中的软件包，请根据终端提示检查安装内容。

### 5.3 启动导航程序

机器人在已有地图的环境中进行定位时，通常需要提前准备与实际场地相对应的地图文件。

当前仓库中尚未提供 RMUC 2025 比赛场地对应的 `rmuc_2025.pcd` 点云地图，因此初次运行导航程序时，建议先采用实时建图的方式。

确认仿真程序仍在运行后，在导航终端中执行以下命令。

```bash
# 进入导航工作区
cd ~/nav2_quickstart_guide/PIONEER_sentry_nav

# 加载 ROS 2 及导航工作区的环境变量
source /opt/ros/jazzy/setup.bash
source install/setup.bash

# 启动导航程序，选择 RMUC 2025 比赛场地并启用实时建图
ros2 launch pb2025_nav_bringup rm_navigation_simulation_launch.py world:=rmuc_2025 slam:=True
```

启动命令中包含两个需要注意的参数。

| 参数 | 含义 |
| --- | --- |
| `world:=rmuc_2025` | 指定当前使用的比赛场地，应与 Gazebo 中加载的场地保持一致 |
| `slam:=True` | 启用同步定位与建图（SLAM）功能，在运行过程中建立环境地图 |

在完成建图并准备好相应的地图文件之前，暂时不要将 `slam` 参数设置为 `False`，否则导航程序可能会因缺少地图文件而无法正常完成定位。

### 5.4 结束仿真

完成本次学习或调试后，建议按照以下顺序关闭程序。

1. 在运行导航程序的终端中按下 `Ctrl+C`，停止导航相关节点。
2. 待导航程序退出后，在终端 A 中按下 `Ctrl+C`，关闭 Gazebo 仿真环境。

如果本次只启动了仿真程序，则直接在终端 A 中按下 `Ctrl+C` 即可。
