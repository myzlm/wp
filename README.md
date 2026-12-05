# wp · 墨韵云盘前端

纯静态单文件（`index.html`，无构建、无依赖、无外部资源），通过 CORS 直连后端 API。
线上：<https://myzlm.github.io/wp/>

后端：`myzlm/my` 仓库的 `server.js`（一体化后端，端口 3001）。

---

## 一、后端地址怎么定的

优先级：**URL 参数 `?api=` > localStorage 记忆 > 自动判定**

| 页面来源 | 后端地址 | 模式 |
|---|---|---|
| `https://myzlm.github.io/wp/` | `https://myzlm.serveousercontent.com` | 隧道（跨网络可用，慢） |
| `http://192.168.x.x:3001/wp/` | 同源（空） | **局域网直连（推荐）** |
| `?api=http://10.0.0.2:3001` | 指定地址 | 手动指定 |

判定依据是 `location.hostname`：是 IP 或 `localhost` → 页面就是后端自己托管的 → 同源直连。

## 二、局域网直连

右上角 🌐 徽章显示当前连接方式：

- **🌐 隧道** — 点开列出可用的内网地址，点一下就跳过去
- **🌐 局域网直连** — 已在内网，传输不受隧道影响

前端启动时会 `GET /api/net/lan-info` 拿内网地址列表，再逐个 `GET /api/net/ping` 探测（1.8s 超时），通了就提示。

**为什么必须整页跳转，不能只切 API 地址？**
`https://myzlm.github.io` → `http://192.168.x.x:3001` 是跨站访问，浏览器要求跨站 cookie 为 `SameSite=None; Secure`，但明文 HTTP 下 `Secure` cookie 不会被保存 —— 跨站 HTTP 传不了登录态。整页跳到内网地址后是同源访问，`SameSite=Lax` 就够用。后端已按协议动态切换 cookie 策略。

## 三、上传链路

`POST /api/drive/up/init` → `PUT /api/drive/up/chunk?uploadId&offset` → `POST /api/drive/up/complete`

分片 8MB 起，失败自动缩片（最低 1MB），连续 4 片顺利再逐级放大。

**核心规则：以服务端的权威进度为准。**

`409 / 499 / 503` 三种响应都带 `received`，客户端一律按它校正偏移：

- 服务端进度领先 → 直接从它停下的位置续传，不重传已收到的字节
- 服务端进度与本地一致且是 409 → 连续 3 次判定"进度无变化"才放弃（防死循环）

看门狗：

| | 值 | 作用 |
|---|---|---|
| 客户端 `CHUNK_STALL_MS` | 45s | 45s 无字节进展 → 放弃本次请求 |
| 服务端 `DRIVE_CHUNK_STALL_MS` | 25s | 25s 无数据 → 释放写锁 + 回报已落盘字节数 |

**服务端必须比客户端先松手**，否则客户端先放弃就拿不到权威进度，重试全被 503 挡回 —— 这就是以前"上传失败但服务端其实传完了"的成因。

失败后还会**打捞**一次：向服务端对齐真实进度，收齐了直接转正，"假失败"变真成功。

## 四、下载

`POST /api/drive/files/:id/unlock` 拿票据 → `GET /api/drive/download/:id?ticket=` 支持 Range。
分片 128KB 起，失败自动降档（最低 16KB），连续成功再升档；每片用唯一 URL 避免连接复用。
服务端限速只对隧道生效，LAN 直连不限速。

## 五、本地导入工具

`GET /api/drive/import/scan` 扫描网盘目录，把「磁盘上有、元数据没有」的孤儿文件列出来，
经确认后 `POST /api/drive/import` 登记入库；同时清理「元数据有、磁盘没了」的幽灵登记。
