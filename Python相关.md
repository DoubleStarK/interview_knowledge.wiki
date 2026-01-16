### fastapi和flask你都有用到吗？这里面的同步异步有什么区别？
- **Flask：同步阻塞 (WSGI)**
Flask 基于 WSGI 协议。当一个请求进来时，服务器（如 gunicorn）会分配一个线程去处理。如果这个请求需要调用外部 API 或查数据库（IO 操作），这个线程就会被阻塞，直到操作完成。

- **FastAPI：异步非阻塞 (ASGI)**
FastAPI 基于 ASGI 协议，原生支持 Python 的 async/await。它运行在一个**事件循环（Event Loop）**中。当遇到 IO 等待时，它会挂起当前任务，立刻去处理下一个请求。