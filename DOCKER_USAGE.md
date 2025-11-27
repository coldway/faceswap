# Docker 使用指南 - 基于 USAGE.md 示例

本指南展示如何在 Docker 容器中运行 FaceSwap 的各种命令，对应 USAGE.md 中的示例。

## ⚠️ 重要提示：Apple Silicon (M1/M2/M3) 用户

**Apple MPS (Metal Performance Shaders) 在 Docker 下无法使用！**

### 为什么？

1. **Docker 架构限制**：Docker Desktop for Mac 运行在 Linux 虚拟机中，无法直接访问 macOS 宿主机的 Metal GPU
2. **依赖不兼容**：Apple Silicon 需要特定的 macOS 依赖（`tensorflow-macos`、`tensorflow-metal`），这些在 Linux 容器中不可用
3. **Metal API 限制**：Metal 是 macOS 专有 API，无法在 Linux 容器中使用

### 解决方案

**如果你使用的是 Apple Silicon Mac (M1/M2/M3 等芯片)，请直接在本机安装 FaceSwap，不要使用 Docker：**

1. **推荐方式**：按照 [INSTALL.md](INSTALL.md) 中的 **"macOS (Apple Silicon) Install Guide"** 章节进行安装
2. **使用 Conda 环境**：Apple Silicon 版本需要使用 Conda 来管理依赖
3. **性能优势**：直接安装可以使用 Metal GPU 加速，训练速度会快很多

### Docker 在 macOS 上的限制

- ✅ **可以使用**：CPU 模式（但速度很慢）
- ❌ **无法使用**：Apple Silicon GPU 加速（MPS/Metal）
- ❌ **无法使用**：NVIDIA GPU（Mac 上通常没有 NVIDIA GPU）

**结论**：如果你有 Apple Silicon Mac，建议直接安装而不是使用 Docker。Docker 更适合 Linux 服务器或 Windows 系统。

---

## 前提条件

1. **安装 Docker**：https://www.docker.com/get-started
2. **GPU 版本额外要求**（仅限 Linux 和 Windows）：
   - 安装 NVIDIA Container Toolkit：https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
   - 重启 Docker 服务
   - **注意**：macOS 上无法使用 NVIDIA GPU（除非是外接的 eGPU，但也不推荐在 Docker 中使用）

## 构建 Docker 镜像

### CPU 版本
```bash
docker build -t faceswap-cpu -f Dockerfile.cpu .
```

**注意**：Dockerfile 已配置为使用 `linux/amd64` 平台，即使在 Apple Silicon Mac 上也会自动使用 x86_64 架构（通过 Rosetta 2 模拟）。这是必需的，因为 TensorFlow 2.10.0 不支持 ARM64 架构。

### GPU 版本（推荐，速度更快）
```bash
docker build -t faceswap-gpu -f Dockerfile.gpu .
```

**注意**：GPU 版本同样使用 `linux/amd64` 平台。在 macOS 上无法使用 GPU 加速（见上文说明）。

## 准备工作：数据目录结构

在主机上创建以下目录结构（示例）：
```
~/faceswap/
├── src/
│   ├── trump/          # 原始 Trump 图片/视频
│   └── cage/           # 原始 Cage 图片/视频
├── faces/              # 提取的人脸（容器内创建）
│   ├── trump/
│   └── cage/
├── models/             # 训练模型（容器内创建）
│   └── trump_cage_model/
└── converted/          # 转换后的结果（容器内创建）
```

## 运行方式

### 方式一：交互式运行（推荐用于学习和测试）

进入容器后手动执行命令：

**CPU 版本：**
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-cpu
```

**GPU 版本：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu
```

### 方式二：直接执行命令（推荐用于生产环境）

直接在 `docker run` 命令中执行命令，无需进入容器。

---

## 1. Extract（提取人脸）

### 示例 1：从图片文件夹提取 Trump 的人脸

**USAGE.md 原命令：**
```bash
python faceswap.py extract -i ~/faceswap/src/trump -o ~/faceswap/faces/trump
```

**Docker CPU 版本：**
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-cpu \
  python faceswap.py extract -i /srv/faceswap/src/trump -o /srv/faceswap/faces/trump
```

**Docker GPU 版本：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -i /srv/faceswap/src/trump -o /srv/faceswap/faces/trump
```

### 示例 2：从视频文件提取 Trump 的人脸

**USAGE.md 原命令：**
```bash
python faceswap.py extract -i ~/faceswap/src/trump.mp4 -o ~/faceswap/faces/trump
```

**Docker CPU 版本：**
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-cpu \
  python faceswap.py extract -i /srv/faceswap/src/trump.mp4 -o /srv/faceswap/faces/trump
```

**Docker GPU 版本：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -i /srv/faceswap/src/trump.mp4 -o /srv/faceswap/faces/trump
```

### 示例 3：提取 Cage 的人脸

**USAGE.md 原命令：**
```bash
python faceswap.py extract -i ~/faceswap/src/cage -o ~/faceswap/faces/cage
```

**Docker GPU 版本：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -i /srv/faceswap/src/cage -o /srv/faceswap/faces/cage
```

---

## 2. Train（训练模型）

### 示例：训练 Trump 和 Cage 的换脸模型

**USAGE.md 原命令：**
```bash
python faceswap.py train -A ~/faceswap/faces/trump -B ~/faceswap/faces/cage -m ~/faceswap/trump_cage_model/
```

**Docker CPU 版本：**
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-cpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/
```

**Docker GPU 版本（推荐）：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/
```

### 带预览的训练

**USAGE.md 原命令：**
```bash
python faceswap.py train -A ~/faceswap/faces/trump -B ~/faceswap/faces/cage -m ~/faceswap/trump_cage_model/ -p
```

**Docker GPU 版本（需要 X11 转发，仅限 Linux）：**
```bash
xhost +local: && \
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -e DISPLAY=${DISPLAY} \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/ -p
```

---

## 3. Convert（转换/换脸）

### 示例：将 Trump 的脸换成 Cage

**USAGE.md 原命令：**
```bash
python faceswap.py convert -i ~/faceswap/src/trump/ -o ~/faceswap/converted/ -m ~/faceswap/trump_cage_model/
```

**Docker CPU 版本：**
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-cpu \
  python faceswap.py convert -i /srv/faceswap/src/trump/ -o /srv/faceswap/converted/ -m /srv/faceswap/models/trump_cage_model/
```

**Docker GPU 版本（推荐）：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py convert -i /srv/faceswap/src/trump/ -o /srv/faceswap/converted/ -m /srv/faceswap/models/trump_cage_model/
```

---

## 4. GUI（图形界面）

### 启动 GUI

**USAGE.md 原命令：**
```bash
python faceswap.py gui
```

**Docker CPU 版本（需要 X11 转发，仅限 Linux）：**
```bash
xhost +local: && \
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -e DISPLAY=${DISPLAY} \
  faceswap-cpu \
  python faceswap.py gui
```

**Docker GPU 版本（需要 X11 转发，仅限 Linux）：**
```bash
xhost +local: && \
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -e DISPLAY=${DISPLAY} \
  faceswap-gpu \
  python faceswap.py gui
```

**注意：** GUI 模式需要 X11 服务器，在 Windows 和 macOS 上可能需要额外的配置（如使用 XQuartz 或 VcXsrv）。

---

## 5. 查看帮助信息

### 查看 extract 帮助
```bash
docker run --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -h
```

### 查看 train 帮助
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py train -h
```

### 查看 convert 帮助
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py convert -h
```

---

## 6. EFFMPEG 工具

### 查看 effmpeg 帮助

**USAGE.md 原命令：**
```bash
python tools.py effmpeg -h
```

**Docker 版本：**
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python tools.py effmpeg -h
```

---

## 路径映射说明

在 Docker 命令中，我们使用 `-v ~/faceswap:/srv/faceswap` 将主机的 `~/faceswap` 目录挂载到容器的 `/srv/faceswap` 目录。

**路径对应关系：**
- 主机：`~/faceswap/src/trump` → 容器：`/srv/faceswap/src/trump`
- 主机：`~/faceswap/faces/trump` → 容器：`/srv/faceswap/faces/trump`
- 主机：`~/faceswap/models/trump_cage_model/` → 容器：`/srv/faceswap/models/trump_cage_model/`

**重要提示：**
- 所有输入和输出路径都应该使用容器内的路径（`/srv/faceswap/...`）
- 确保主机上的目录存在且有正确的权限
- 如果使用绝对路径，请相应调整挂载点

---

## 实用技巧

### 1. 后台运行长时间任务

对于训练任务，可以使用 `-d` 参数在后台运行：
```bash
docker run -d --name faceswap-train \
  --runtime=nvidia \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/
```

查看日志：
```bash
docker logs -f faceswap-train
```

### 2. 使用环境变量

可以设置环境变量来配置 FaceSwap：
```bash
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  -e FACESWAP_BACKEND=nvidia \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/
```

### 3. 限制资源使用

限制 CPU 和内存使用：
```bash
docker run --runtime=nvidia --rm -it \
  --cpus="4" \
  --memory="8g" \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/
```

---

## 常见问题

### Q: 如何查看容器内的工作目录？
A: 容器的工作目录是 `/faceswap`，但建议使用挂载的 `/srv/faceswap` 来存储数据。

### Q: 训练过程中如何停止？
A: 在交互式模式下，按 `Ctrl+C` 或 `Enter` 键停止训练。模型会自动保存。

### Q: 如何更新 FaceSwap？
A: 重新构建 Docker 镜像即可获取最新版本：
```bash
docker build -t faceswap-gpu -f Dockerfile.gpu .
```

### Q: 构建时出现 "Could not find a version that satisfies the requirement tensorflow-cpu" 错误？
A: 这通常发生在尝试使用 ARM64 平台构建时，因为 TensorFlow 2.10.0 **不支持 ARM64 架构**。解决方案：
- **Dockerfile 已配置**：默认强制使用 `linux/amd64` 平台
- **不要覆盖平台**：不要使用 `--build-arg TARGETPLATFORM=linux/arm64`，这会导致构建失败
- **正确构建方式**：
  ```bash
  # 直接构建（使用默认的 linux/amd64）
  docker build -t faceswap-cpu -f Dockerfile.cpu .
  
  # 或者显式指定平台（推荐）
  docker build --platform linux/amd64 -t faceswap-cpu -f Dockerfile.cpu .
  ```
- **注意**：在 Apple Silicon 上使用 x86_64 镜像会通过 Rosetta 2 模拟运行，性能会有所下降

### Q: 构建时出现 "RedundantTargetPlatform" 警告？
A: 这是 Docker 的警告，提示 `--platform=linux/amd64` 是冗余的。**可以忽略此警告**，因为：
- 我们需要强制使用 `linux/amd64` 以确保 TensorFlow 兼容性
- 这是必要的限制，不是错误
- 构建仍然会成功完成

### Q: Windows/macOS 如何使用 GUI？
A: 需要安装 X11 服务器：
- Windows: VcXsrv 或 Xming
- macOS: XQuartz

然后设置 DISPLAY 环境变量。

### Q: 我在 macOS (Apple Silicon) 上可以使用 Docker 的 GPU 加速吗？
A: **不可以**。Apple MPS/Metal 在 Docker 中无法使用，因为：
- Docker Desktop for Mac 运行在 Linux 虚拟机中
- Metal API 是 macOS 专有的，无法在 Linux 容器中访问
- 建议直接在本机安装 FaceSwap（参考 INSTALL.md 的 macOS Apple Silicon 安装指南）

### Q: macOS 上使用 Docker 会有什么性能影响？
A: 在 macOS 上使用 Docker 只能使用 CPU 模式，训练速度会非常慢（可能需要数周）。强烈建议 Apple Silicon 用户直接安装而不是使用 Docker。

---

## 完整工作流示例

以下是一个完整的工作流，展示如何使用 Docker 完成整个换脸过程：

```bash
# 1. 构建镜像（只需执行一次）
docker build -t faceswap-gpu -f Dockerfile.gpu .

# 2. 提取 Trump 的人脸
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -i /srv/faceswap/src/trump -o /srv/faceswap/faces/trump

# 3. 提取 Cage 的人脸
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py extract -i /srv/faceswap/src/cage -o /srv/faceswap/faces/cage

# 4. 训练模型（这可能需要数小时）
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py train -A /srv/faceswap/faces/trump -B /srv/faceswap/faces/cage -m /srv/faceswap/models/trump_cage_model/

# 5. 转换视频/图片
docker run --runtime=nvidia --rm -it \
  -v ~/faceswap:/srv/faceswap \
  faceswap-gpu \
  python faceswap.py convert -i /srv/faceswap/src/trump/ -o /srv/faceswap/converted/ -m /srv/faceswap/models/trump_cage_model/
```

---

## macOS 用户特别说明

### Apple Silicon (M1/M2/M3) 用户

**重要**：如果你使用的是 Apple Silicon Mac，**强烈建议不要使用 Docker**，原因如下：

#### 为什么 Docker 不适合 Apple Silicon？

1. **无法使用 GPU 加速**
   - Docker 容器运行在 Linux 虚拟机中，无法访问 macOS 的 Metal GPU
   - 只能使用 CPU 模式，训练速度极慢（可能需要数周）
   - 无法使用 Apple MPS (Metal Performance Shaders)

2. **性能损失巨大**
   - 直接安装可以使用 Metal GPU，训练速度快 10-50 倍
   - Docker 中只能使用 CPU，性能差距巨大

3. **依赖不兼容**
   - Apple Silicon 需要 `tensorflow-macos` 和 `tensorflow-metal`
   - 这些依赖只能在 macOS 上运行，无法在 Linux 容器中使用

#### 推荐方案

**直接在本机安装 FaceSwap**，按照 [INSTALL.md](INSTALL.md) 中的 **"macOS (Apple Silicon) Install Guide"** 进行安装：

```bash
# 1. 安装 Conda (Miniforge)
# 下载：https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh

# 2. 创建环境
conda create --name faceswap python=3.10
conda activate faceswap

# 3. 克隆仓库
git clone --depth 1 https://github.com/deepfakes/faceswap.git
cd faceswap

# 4. 运行安装脚本
python setup.py
```

安装完成后，可以直接使用 Metal GPU 加速，性能会好很多。

### Intel Mac 用户

Intel Mac 用户可以使用 Docker，但同样只能使用 CPU 模式（除非有外接 NVIDIA eGPU，但也不推荐在 Docker 中使用）。

**建议**：
- 如果有 NVIDIA eGPU，考虑直接在 Linux 或 Windows 上使用
- 如果没有 GPU，CPU 模式在 Docker 和直接安装性能相近

---

更多信息请参考：
- [INSTALL.md](INSTALL.md) - 安装指南（包含 macOS Apple Silicon 详细说明）
- [USAGE.md](USAGE.md) - 使用指南
- [FaceSwap Forum](https://faceswap.dev/forum) - 社区支持

