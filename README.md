# Industrial-grade-TCP-communication-library

A more robust and user-friendly Python TCP RPC communication library  

一款高健壮、极简易用的工业级 Python TCP RPC 通信库

---

# Python-TCP-RPC-Framework
✨ Lightweight Python TCP dual-way RPC communication framework  

✨ 轻量级 Python TCP 双向 RPC 通信框架

## 📋 项目简介 | Introduction
Implemented based on native Socket, built-in TCP sticky packet handling, decorator routing and dual-way request-response. Support multi-client isolation, asynchronous queue sending/receiving and hook function extension, out-of-the-box.

基于原生 Socket 开发，内置 TCP 粘包处理、装饰器路由、双向请求响应能力；支持多客户端隔离、异步队列收发、钩子函数扩展，开箱即用无需复杂配置。

## 🎯 核心特性 | Core Features
- 🧩 Built-in fixed header, automatic TCP sticky packet & fragment handling  
  🧩 内置固定包头，自动处理 TCP 粘包/分包
- 🎋 Use `@response` decorator to register RPC callable methods  
  🎋 装饰器 `@response` 声明可被远程调用的方法
- 🔁 Server ↔ Client **two-way cross function calling**  
  🔁 服务端 ↔ 客户端 双向互相调用函数
- 🆔 Unique UUID for each client, accurate isolation & communication  
  🆔 客户端唯一 UUID 标识，多客户端精准隔离通信
- ⚙️ Thread-safe send/recv queue, asynchronous non-blocking communication  
  ⚙️ 线程安全收发队列，异步非阻塞通信
- 🧹 Automatically discard expired delayed response to avoid dirty data pollution  
  🧹 自动过滤网络超时过期脏响应，杜绝旧数据污染
- 🪝 Support custom hook callbacks for start / connect / close events  
  🪝 支持启动/连接/关闭自定义钩子回调
- 📦 Dual mode: raw TCP stream + RPC request, clear responsibility division  
  📦 原生 TCP 流 + RPC 请求双模式，场景职责分离

## 🚀 快速使用 | Quick Start
### 1. 继承扩展服务端/客户端 | Inherit & Custom Server/Client
```python
class ServerTest(Server):
    def __init__(self, ip='127.0.0.1', port=10274):
        super().__init__(ip, port)

    # 自定义请求式消息 | Custom RPC method
    @response
    def addition(self, m, n):
        return m + n

    # 覆写消息处理回调 | Override message handler
    def handle_message(self, client_id, msg):
        print(f"【覆写后】服务器接收到客户端【{client_id}】的消息：{msg.decode()}")

class ClientTest(Client):
    def __init__(self, server_ip='127.0.0.1', server_port=10274):
        super().__init__(server_ip, server_port)

    # 自定义请求式消息 | Custom RPC method
    @response
    def multiplication(self, m, n):
        return m * n

    # 覆写消息处理回调 | Override message handler
    def handle_message(self, msg):
        print(f"【覆写后】客户端接收到【服务器】的消息：{msg.decode()}")
```

### 2. 启动通信 & RPC 调用 | Start & RPC Call
#### 一键启动 | One-click Start
```python
# 实例化服务器 | Init Server
server = ServerTest(ip='127.0.0.1', port=10274)
server.start()  # 开启服务器 | Start server

# 实例化客户端 | Init Client
client = ClientTest(server_ip='127.0.0.1', server_port=10274)
client.start()  # 开启客户端 | Start client
```

#### 普通消息发送 | Normal Message Send
```python
# 获取客户端ID | Get client uuid
client_id = list(server.clients.keys())[0]
# 定向发送消息 | Send message to specified client
server.send_to(client_id, "服务器发送的消息测试".encode())
# 客户端发送消息 | Client send message to server
client.send("客户端发送的消息测试".encode())
```

#### RPC 等待响应调用 | RPC Request & Response
```python
# 服务端调用客户端方法 | Server call client method
result = server.request(client_id, name="multiplication", headers={"m": 2, "n": 3}, timeout=1)
print(f"服务器发起的请求结果，理应为6：{result}")

# 客户端调用服务端方法 | Client call server method
result = client.request(name="addition", headers={"m": 2, "n": 3}, timeout=1)
print(f"客户端发起的请求结果，理应为5：{result}")
```

#### 安全关闭自动清理 | Safe Close & Auto Clean
```python
client.close()
time.sleep(0.1)
server.close()
```

## 💡 设计亮点 | Design Highlights
1. No redundant config, **decorator as route**, no manual registration  
   无需额外配置，装饰器即路由，无需手动注册接口
2. Built-in RPC timeout mechanism, auto tolerance for network jitter  
   RPC 自带超时机制，网络波动自动容错
3. Expired delayed responses will be discarded automatically  
   超时延迟响应自动丢弃，不污染下次请求
4. Pure native Python, no third-party dependencies  
   纯原生 Python 实现，零第三方依赖
5. Clear structure, easy secondary development and project embedding  
   代码结构清晰，易二次开发、可嵌入任意项目

## 🌐 适用场景 | Application Scenarios
Intranet service communication, robot interaction, inter-process communication, lightweight microservice invocation.

内网服务通信、机器人交互、进程间通信、小型轻量微服务调用场景 🚀
