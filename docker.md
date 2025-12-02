### Union File System
- 概念：
    - 把多个分支（目录结构）组合在一起，形成虚拟文件系统
    - 只有改动部分会被记录下来，底层内容不变
- 核心特性：
    - 分层
    - 写复制（copy on write），将修改的文件复制到可写层
    - 支持多种类型AUFS，OverlayFS，BTRFS，DeviceMapper
<img width="933" height="360" alt="image" src="https://github.com/user-attachments/assets/8c7b14f2-a201-410f-b793-6d5494c41609" />

### UFS 之 OverlayFS
- 结构：分为upper dir（容器层）和lower dir（镜像层），merged（对外展示）
- 读取逻辑：
    - 容器层不存在的文件，需要读取镜像层
    - 只存在于容器层的文件，直接读取容器层
    - 同时存在，会读取容器层文件，镜像层文件会被隐藏
    - 第一次修改容器层不存在的文件时，执行copy，再修改
    - 删除文件时，在 镜像层 创建一个whiteout文件隐藏之；删除目录时，容器层 创建一个不透明目录


