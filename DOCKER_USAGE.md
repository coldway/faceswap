# Docker 使用指南 - 基于 USAGE.md 示例

本指南展示如何在 Docker 容器中运行 FaceSwap 的各种命令，对应 USAGE.md 中的示例。

## 前提条件

1. **安装 Docker**：https://www.docker.com/get-started
2. **GPU 版本额外要求**：
   - 安装 NVIDIA Container Toolkit：https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
   - 重启 Docker 服务

## 构建 Docker 镜像

### CPU 版本
```bash
docker build -t faceswap-cpu -f Dockerfile.cpu .
```

### GPU 版本（推荐，速度更快）
```bash
docker build -t faceswap-gpu -f Dockerfile.gpu .
```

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

### Q: Windows/macOS 如何使用 GUI？
A: 需要安装 X11 服务器：
- Windows: VcXsrv 或 Xming
- macOS: XQuartz

然后设置 DISPLAY 环境变量。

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

更多信息请参考：
- [INSTALL.md](INSTALL.md) - 安装指南
- [USAGE.md](USAGE.md) - 使用指南
- [FaceSwap Forum](https://faceswap.dev/forum) - 社区支持

