## 整体流程

```mermaid
graph TB
A[安装GCC11和G++11] --> B[设置代用项]
B --> C[安装GIT LFS]
C --> D[克隆IssacSim最新版本代码]
D --> E[编译IssacSim并下载相关必要的Python库]
E --> F[设置相关变量]
F --> G[启动！]
```


1、首先安装GCC-11，和G++11：

```bash
sudo apt update && sudo apt install -y gcc-11 g++-11
```

但是不要惊慌，这个操作并不会覆盖掉你当前DGX Spark预装的GCC13和G++13：

```bash
gcc (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

2、现在我们需要使用`update-alternatives`命令来将我们的GCC和G++11编译器作为**备胎**：

```bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 200
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 200
```

我们来拆解一下这个命令在干啥：

- update-alternatives：用于像Ubuntu系统注册一个新的二进制兼容可选项。
- --install：安装动作，，当系统自带的gcc13因为二进制兼容性无法编译IssacSim时，派它出场顶上。
- 200表明这个可选二进制的优先级，跟Linux FS上的权限码没有关系，它就是用来标识给update-alternatives命令看的

3、安装git lfs：

```bash
sudo apt install git-lfs -y
```

使用下面的命令来验证git lfs是否被正确安装了：

```bash
git lfs install
```

当出现：

```
Git LFS initialized.
```

说明你的git lfs安装成功了。

4、克隆IssacSim的仓库：

```bash
git clone --depth=1 --recursive https://github.com/isaac-sim/IsaacSim
cd IsaacSim
# 使用build.sh脚本一键傻瓜式编译IssacSim源码
./build.sh
```

这期间你可能会遇到各种各样的网络问题....

不过，当你看到：

```bash
BUILD (RELEASE) SUCCEEDED (Took 611.80 seconds)
```

恭喜你，离胜利不远了！

5、设置Issac启动时必要的环境变量：

```bash
export ISAACSIM_PATH="${PWD}/_build/linux-aarch64/release"
export ISAACSIM_PYTHON_EXE="${ISAACSIM_PATH}/python.sh"
```

- ISAACSIM_PATH：用于指定你的IssacSim编译产出物的位置
- ISAACSIM_PYTHON_EXE：用于指定你的IssacSim从哪儿加载Python可执行程序，方便后续使用Python Briedge的时候进行调用

6、设置预加载库位置：

```bash
export LD_PRELOAD="$LD_PRELOAD:/lib/aarch64-linux-gnu/libgomp.so.1"
```

> [!WARNING]
> 需要特别注意的是，这条命令仅对于DGX Spark或者其他Jetson家族产品有效，因为NVIDIA的预装版Ubuntu会把这些常用的静态链接库放在这里。如果您是自己组建的工作站，需要确认libgomp.so.1文件的真实位置

7、启动IssacSim

```bash
${ISAACSIM_PATH}/isaac-sim.sh
```



