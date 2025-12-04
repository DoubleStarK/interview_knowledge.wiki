### 管道与命名管道（进程间通信）
- 匿名管道Pipe，半双工，只能用于父子进程之间的通信，可以通过系统调用pip1创建，返回两个文件描述符，shell命令的 | 就是管道
- 命名管道Named Pipe，可以用于任意两个进程之间的通信，可以通过系统调用mkfifo创建，生成一个特殊文件
- 消息队列Message Queue，通过保存在内核中的消息列表进行通信
- 共享内存Shared Memory，最快的ipc方式，需要引入锁机制
- 信号Signal，属于一种异步通信模式，通常用于异常处理
- 信号量Semaphore，主要用于进程间同步和互斥，通过P- V+操作一个计数器，计数器小于0代表上锁了
- 套接字Socket，能实现跨网络通信
- 内存映射文件，允许进程将文件映射到自己的内存空间
- rpc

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
- 结构：分为upper dir（容器层，读写）和lower dir（镜像层,只读），merged（对外展示），work（fs工作区，copy文件的时候用）
- 读取逻辑：
    - 容器层不存在的文件，需要读取镜像层
    - 只存在于容器层的文件，直接读取容器层
    - 同时存在，会读取容器层文件，镜像层文件会被隐藏
    - 第一次修改容器层不存在的文件时，执行copy，再修改
    - 删除文件时，在 镜像层 创建一个whiteout文件隐藏之；删除目录时，容器层 创建一个不透明目录

### OverlayFS实践
```bash
root@6e3963ca8ae2:/etc# mkdir -p /tmp/overlay/{lower,upper,work,merged}
root@6e3963ca8ae2:/etc# cd /tmp/overlay/
root@6e3963ca8ae2:/tmp/overlay# ls
lower  merged  upper  work
root@6e3963ca8ae2:/tmp/overlay# mount -t overlay overlay -o lowerdir=/tmp/overlay/lower/,upperdir=/tmp/overlay/upper/,workdir=/tmp/overlay/work/ /tmp/overlay/merged # 挂载，第二个overlay只是个占位符
# 接下来在lower层新建两个文件original.txt,shared.txt，在merge层对original.txt进行修改，新建new_file.txt,删除shared.txt,新建文件夹new_dir/
# 视图将变成如下：
```
<img width="237" height="123" alt="image" src="https://github.com/user-attachments/assets/52c9a8f2-252d-4e79-80ca-890fe70f8187" />


### Docker network
- bridge模式：docker0网桥相当于路由器，容器相当于电脑，通过nat技术实现端口映射；适合单机部署，多容器需要相互通信
<img width="348" height="568" alt="image" src="https://github.com/user-attachments/assets/10202673-930d-4820-a65d-28f2d9c998e9" />

- host模式：共享宿主机网络，通信效率高。
<img width="509" height="536" alt="image" src="https://github.com/user-attachments/assets/0fbefbf6-87e6-43e2-9644-b31bc93031b8" />

- null模式：容器内只有回环地址

- container模式：允许容器加入其他容器的网络命名空间，共享网络环境

<img width="1008" height="498" alt="image" src="https://github.com/user-attachments/assets/6168a44f-0ab5-43b5-9f96-0d136392f00b" />

### 容器进程启动
- docker daemon（接受用户命令） -> containerd（创建容器） -> runc（创建namespace，设置cgroups，挂载文件系统，执行容器进程） -> linux kernel -> container
<img width="1043" height="387" alt="image" src="https://github.com/user-attachments/assets/e4f07195-1a7e-432c-ab30-082ea01ee1ed" />

