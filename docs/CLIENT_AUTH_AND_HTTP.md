# CLIENT 权限与请求层开发者文档

> 本文档覆盖 CLIENT 端三个核心模块：动态菜单裁剪 (`util.menu.js`)、localStorage 持久化 (`util.strotage.js`)、HTTP 请求与文件下载 (`api/server.js`)。
> 所有源码路径均相对于 `CLIENT/src/`。

---

## 目录

1. [模块总览](#1-模块总览)
2. [存储层 — util.strotage.js](#2-存储层--utilstrotagejs)
3. [动态菜单 — util.menu.js](#3-动态菜单--utilmenujs)
4. [权限判断决策树](#4-权限判断决策树)
5. [HTTP 请求层 — api/server.js](#5-http-请求层--apiserverjs)
6. [401 跳转与 temptoken 分工](#6-401-跳转与-temptoken-分工)
7. [文件导出 — downloadFile 拦截器链路](#7-文件导出--downloadfile-拦截器链路)
8. [错误码速查表](#8-错误码速查表)

---

## 1. 模块总览

```
┌─────────────────────────────────────────────────────────────┐
│                        Vue Router                           │
│   router.options.routes[0].children (asyncRoutes)           │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌──────────────────────────┐       ┌──────────────────────────┐
│   util.menu.js           │◄──────│   util.strotage.js       │
│   menuList()             │  get  │   (localStorage 封装)    │
│   filterAsyncRouter()    │       │                          │
│   hasPermission()        │       │  key 前缀: {t}-{v}-      │
└──────────────────────────┘       └──────────────────────────┘
                                            ▲
                                            │ get('token')
                                            │ get('tempToken')
                                            │ get('perms')
┌──────────────────────────┐                │
│   api/server.js          │────────────────┘
│   AxiosService (单例)    │
│   请求/响应拦截器         │
│   downloadFile()         │
│   handleRequestError()   │
└──────────────────────────┘
```

| 模块 | 文件路径 | 职责 |
|------|---------|------|
| 存储层 | `libs/util.strotage.js` | localStorage 读写，统一 key 前缀与系统数据存储 |
| 动态菜单 | `libs/util.menu.js` | 根据权限列表裁剪路由表，生成侧边栏菜单 |
| 请求层 | `api/server.js` | Axios 封装、拦截器、文件下载、统一错误处理 |

---

## 2. 存储层 — util.strotage.js

> **文件名说明**：源文件名为 `util.strotage.js`（"storage" 的历史拼写），引用时须保持原名。

### 2.1 Key 前缀策略

所有普通数据 key 均拼接以下前缀后写入 `localStorage`：

```
前缀 = {VITE_APP_WEB_TITLE}-{VITE_APP_WEB_VERSION}-
```

| 环境变量 | 回退默认值 | 说明 |
|---------|-----------|------|
| `VITE_APP_WEB_TITLE` | `zyadmin` | 应用标识，区分同域下不同后台实例 |
| `VITE_APP_WEB_VERSION` | `1.0.0` | 版本号，升级后自动隔离旧版缓存 |

**实际存储 key 示例**（假设 TITLE=`zyadmin`, VERSION=`1.0.0`）：

| 业务 key | localStorage 实际 key | 用途 |
|---------|----------------------|------|
| `token` | `zyadmin-1.0.0-token` | 用户鉴权令牌 |
| `tempToken` | `zyadmin-1.0.0-tempToken` | 临时令牌（详见 §6） |
| `perms` | `zyadmin-1.0.0-perms` | 用户权限标识数组 |
| `sys` | `zyadmin-1.0.0-sys` | 系统级持久数据（独立 API） |

### 2.2 普通数据 API

```
dbUtils.set(key, value)   // 写入；对象/数组自动 JSON.stringify
dbUtils.get(key)          // 读取；自动 JSON.parse，解析失败返回原始字符串
dbUtils.remove(key)       // 删除单个 key
dbUtils.clear()           // 清空所有带当前前缀的 key（正则匹配）
```

**`clear()` 的清理范围**：遍历 `localStorage`，仅删除以 `{t}-{v}-` 开头的 key，不影响同域其他应用的数据。

### 2.3 系统数据 API（独立 key `sys`）

```
dbUtils.sysSet(value)     // 合并写入（对象浅合并 / 数组 push / 首次直接赋值）
dbUtils.sysGet()          // 读取系统数据
dbUtils.sysRemove()       // 删除系统数据
```

`sysSet` 的合并逻辑：
- 已有数据为 **对象** → `{ ...旧数据, ...新数据 }` 浅合并
- 已有数据为 **数组** → `push` 追加
- 无已有数据 → 直接赋值

---

## 3. 动态菜单 — util.menu.js

### 3.1 入口函数 `menuList()`

```javascript
import { menuList } from '@/libs/util.menu'
```

**执行流程**：

```
menuList()
  │
  ├─ 1. 从 router.options.routes[0].children 取出全部异步路由
  │     并过滤掉 hidden === true 的顶级路由
  │
  ├─ 2. 从 localStorage 读取 perms 权限列表
  │     dbUtils.get('perms')
  │
  ├─ 3. perms 为空 / 长度为 0？
  │     ├─ YES → dbUtils.clear() 清空全部缓存
  │     │        → router.replace('/login') 强制重新登录
  │     │        → return（不返回菜单）
  │     └─ NO → 继续
  │
  ├─ 4. perms 包含 '*' ？
  │     ├─ YES → 超级管理员，返回全部 asyncRoutes（不过滤）
  │     └─ NO  → 调用 filterAsyncRouter(asyncRoutes, perms) 按权限裁剪
  │
  └─ 5. 返回裁剪后的路由数组，供侧边栏渲染
```

### 3.2 `filterAsyncRouter(routes, perms)` 裁剪规则

该函数**递归**遍历路由树，规则如下：

| 条件 | 处理 |
|------|------|
| `route.hidden === true` | **跳过**，无论有无子路由 |
| 有 `children` 且 `hidden !== true` | **先递归过滤 children**；若过滤后 `children.length > 0` 则保留该父路由，否则丢弃 |
| 无 `children` 且 `hidden !== true` | 调用 `hasPermission(perms, route)` 判断 |

**关键特性**：
- **深度优先**：先递归处理子路由，再决定是否保留父路由
- **父路由隐式保留**：父路由本身不做权限判断，只要过滤后仍有可见子路由就保留
- **不可变**：通过 `{...route}` 浅拷贝，不修改原始路由配置

### 3.3 `hasPermission(perms, route)` 判断逻辑

```
hasPermission(perms, route)
  │
  ├─ route.meta 存在 且 route.meta.perms 存在？
  │   ├─ YES → perms.some(perm => route.meta.perms.includes(perm))
  │   │        即：用户权限列表中 任一权限 出现在路由 meta.perms 中 → true
  │   └─ NO  → true（未声明权限要求的路由默认放行）
```

**匹配语义**：交集判断（用户 perms ∩ route.meta.perms ≠ ∅ 即通过），不是包含关系。

---

## 4. 权限判断决策树

```
                        ┌──────────────┐
                        │  menuList()  │
                        └──────┬───────┘
                               │
                     ┌─────────▼─────────┐
                     │ perms = get('perms')│
                     └─────────┬─────────┘
                               │
                    ┌──────────▼──────────┐
                    │  perms 为空/长度=0?  │
                    └────┬───────────┬────┘
                    YES  │           │  NO
          ┌──────────────▼──┐   ┌────▼──────────────┐
          │ dbUtils.clear() │   │ perms.includes('*')│
          │ replace('/login')│   └────┬───────────┬──┘
          │ return (无菜单) │   YES  │           │  NO
          └─────────────────┘  ┌─────▼─────┐  ┌───▼──────────────────┐
                               │ 返回全部   │  │ filterAsyncRouter()  │
                               │ asyncRoutes│  │ 递归裁剪             │
                               └───────────┘  └───┬──────────────────┘
                                                  │
                                    ┌─────────────▼──────────────┐
                                    │  遍历每个 route              │
                                    └─────────────┬──────────────┘
                                                  │
                                   ┌──────────────▼──────────────┐
                                   │  route.hidden === true ?     │
                                   └────┬───────────────────┬────┘
                                   YES  │                   │  NO
                         ┌──────────────▼──┐    ┌──────────▼──────────┐
                         │  跳过 (不保留)   │    │  有 children ?       │
                         └─────────────────┘    └────┬───────────┬────┘
                                                YES  │           │  NO
                              ┌─────────────────────▼──┐  ┌──────▼─────────────┐
                              │ 递归过滤 children       │  │ hasPermission()    │
                              │ 过滤后 children.length>0│  └────┬──────────┬────┘
                              │ → 保留父路由            │  true │          │ false
                              │ 否则丢弃                │  ┌────▼────┐  ┌──▼──────────┐
                              └─────────────────────────┘  │ 保留路由 │  │ 丢弃路由     │
                                                           └─────────┘  └─────────────┘

    ┌──────────────────────────────────────────────────────────────┐
    │                  hasPermission(perms, route)                 │
    │                                                              │
    │   route.meta?.perms 存在？                                   │
    │     ├─ 否 → true (默认放行)                                  │
    │     └─ 是 → perms.some(p => route.meta.perms.includes(p))    │
    │              用户 perms 中 任一值 出现在 meta.perms → true    │
    └──────────────────────────────────────────────────────────────┘
```

### Mermaid 版本（可渲染）

```mermaid
flowchart TD
    A[menuList] --> B["perms = dbUtils.get('perms')"]
    B --> C{perms 为空?}
    C -- YES --> D["dbUtils.clear()\nrouter.replace('/login')"]
    C -- NO --> E{"perms.includes('*')?"}
    E -- YES --> F[返回全部 asyncRoutes]
    E -- NO --> G["filterAsyncRouter(routes, perms)"]

    G --> H{route.hidden?}
    H -- YES --> I[跳过]
    H -- NO --> J{有 children?}

    J -- YES --> K[递归过滤 children]
    K --> L{"children.length > 0?"}
    L -- YES --> M[保留父路由]
    L -- NO --> N[丢弃]

    J -- NO --> O{hasPermission?}
    O -- YES --> M
    O -- NO --> N

    O --> P{"route.meta.perms\n存在?"}
    P -- 否 --> Q["true (默认放行)"]
    P -- 是 --> R{"用户 perms ∩\nmeta.perms ≠ ∅?"}
    R -- YES --> Q
    R -- NO --> S["false (拒绝)"]
```

---

## 5. HTTP 请求层 — api/server.js

### 5.1 Axios 实例配置

```javascript
const instance = axios.create({
    timeout: 5000,   // 全局超时 5 秒
});
```

`AxiosService` 采用**单例模式**，对外导出唯一实例 `axiosService`。

### 5.2 请求方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `get` | `get(url, params?)` | GET 请求 |
| `post` | `post(url, data?, params?, responseType?)` | POST 请求，可指定 `responseType` |
| `put` | `put(url, data?, params?)` | PUT 请求 |
| `delete` | `delete(url, params?)` | DELETE 请求 |

**文件导出时必须传 `responseType: 'blob'`**：

```javascript
axiosService.post('/api/export', payload, null, 'blob')
```

### 5.3 请求拦截器

每个请求发出前自动注入两个 Header：

| Header | 数据来源 | 说明 |
|--------|---------|------|
| `authorization` | `dbUtils.get('token')` | 主鉴权令牌 |
| `temptoken` | `dbUtils.get('tempToken')` | 临时令牌（详见 §6） |

```javascript
config.headers.authorization = dbUtils.get('token')
config.headers.temptoken     = dbUtils.get('tempToken')
```

### 5.4 响应拦截器

```
response.headers['content-type']
  │
  ├─ application/octet-stream
  │  或 application/vnd.openxmlformats-...sheet
  │  → downloadFile(response)    // 触发浏览器文件下载
  │
  └─ 其他 (JSON 等)
     → Promise.resolve(response.data)  // 返回解析后的 data
```

---

## 6. 401 跳转与 temptoken 分工

### 6.1 双 Token 机制

| Token | 存储 key | 请求 Header | 生命周期 | 用途 |
|-------|---------|------------|---------|------|
| **token** | `token` | `authorization` | 长期（登录后获取） | 主鉴权凭证，标识用户身份 |
| **tempToken** | `tempToken` | `temptoken` | 短期/一次性 | 临时授权场景（如免登跳转、文件预览、第三方回调等） |

**设计意图**：
- `token` 是用户登录态的核心凭证，贯穿整个会话。
- `temptoken` 用于不需要完整登录态或需要额外短期授权的场景，与主 token 解耦，避免主 token 暴露在非标准请求中。
- 两者同时携带，后端可按业务需要选择校验其中一个或同时校验。

### 6.2 401 响应处理逻辑

```
收到 HTTP 401 响应
  │
  ├─ response.data.message === 'Token不存在或已过期' ？
  │   │
  │   ├─ YES（token 彻底失效）
  │   │   1. router.replace('/')           ← 跳转到首页/登录页
  │   │   2. ZyNotification.error(...)     ← 弹窗提示"账号已过期,请重新登录"
  │   │   3. Promise.reject(...)           ← 中断当前请求链
  │   │
  │   └─ NO（其他 401 原因，如权限不足、temptoken 无效等）
  │       1. ZyNotification.error(...)     ← 仅弹窗提示，不跳转
  │       2. Promise.reject(...)           ← 中断当前请求链
  │                                          调用方可 catch 后自行处理
  │
  └─ 不会触发路由跳转的场景：
      - 接口级别权限不足（有登录态但无权访问该接口）
      - temptoken 单独校验失败
      - 其他自定义 401 消息
```

**关键区别**：
- **Token 过期** → 全局跳转，用户必须重新登录
- **其他 401** → 仅通知，保持当前页面，由业务层决定后续操作

---

## 7. 文件导出 — downloadFile 拦截器链路

> 本章独立描述文件导出的完整链路，从发起请求到浏览器触发下载。

### 7.1 完整调用链

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. 业务层发起请求                                                │
│    axiosService.post('/api/export', payload, null, 'blob')      │
│    ⚠️ 必须传 responseType: 'blob'                                │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. 请求拦截器 (Request Interceptor)                              │
│    ├─ headers.authorization = dbUtils.get('token')              │
│    └─ headers.temptoken     = dbUtils.get('tempToken')          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. 服务端响应                                                     │
│    Content-Type: application/octet-stream                       │
│      或 application/vnd.openxmlformats-officedocument.          │
│         spreadsheetml.sheet                                     │
│    X-Filename: <url-encoded 文件名>                              │
│    Body: 二进制流 (Blob)                                         │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. 响应拦截器 (Response Interceptor)                             │
│    检测 content-type 匹配文件类型                                 │
│    → 调用 downloadFile(response)                                 │
│    ⚠️ 注意：此处不返回 Promise，调用方不会拿到 response.data       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. downloadFile(response)                                        │
│                                                                  │
│    a. 从 response.data 创建 Blob                                 │
│       const url = URL.createObjectURL(new Blob([response.data])) │
│                                                                  │
│    b. 从响应头获取文件名                                          │
│       const filename = response.headers['x-filename']            │
│                                                                  │
│    c. 通过 axios.get(url, {responseType:'blob'}) 二次获取 Blob    │
│       ⚠️ 这里用 axios 对 blob URL 再发一次 GET                    │
│                                                                  │
│    d. 触发下载                                                    │
│       ├─ IE (window.navigator.msSaveBlob 存在)                   │
│       │  → navigator.msSaveBlob(blob, decodedFilename)           │
│       │                                                          │
│       └─ 现代浏览器                                               │
│          1. 创建 <a> 元素                                         │
│          2. link.href = URL.createObjectURL(blob)                │
│          3. link.download = decodeURIComponent(filename)         │
│          4. link.click()  模拟点击                                │
│          5. link.remove()  清理 DOM                               │
│          6. URL.revokeObjectURL(url)  释放内存                    │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Mermaid 时序图

```mermaid
sequenceDiagram
    participant Biz as 业务层
    participant Req as 请求拦截器
    participant Srv as 服务端
    participant Res as 响应拦截器
    participant DL as downloadFile()
    participant Browser as 浏览器下载

    Biz->>Req: post('/api/export', data, null, 'blob')
    Req->>Req: 注入 authorization + temptoken
    Req->>Srv: HTTP POST (携带双 Token)
    Srv-->>Res: 200 / Content-Type: octet-stream<br/>X-Filename: report.xlsx
    Res->>Res: 检测 content-type 为文件类型
    Res->>DL: downloadFile(response)

    DL->>DL: 读取 response.headers['x-filename']
    DL->>DL: URL.createObjectURL(Blob)
    DL->>Browser: axios.get(blobURL) → 二次获取 Blob

    alt IE 浏览器
        Browser->>Browser: navigator.msSaveBlob()
    else 现代浏览器
        Browser->>Browser: 创建 <a download> 并 click()
        Browser->>Browser: 清理 URL + DOM
    end
```

### 7.3 注意事项

| 项目 | 说明 |
|------|------|
| **必须传 `responseType: 'blob'`** | 否则 Axios 会将二进制流解析为损坏的 JSON/文本 |
| **`X-Filename` 必须 URL-encode** | 代码中使用 `decodeURIComponent` 解码，服务端需对应编码 |
| **拦截器不返回数据给调用方** | `downloadFile` 没有 `return`，调用方的 `.then()` 不会收到 `response.data` |
| **二次 GET** | `downloadFile` 内部通过 `axios.get(blobURL, {responseType:'blob'})` 再次请求，这是为了兼容部分浏览器的 Blob 处理 |
| **IE 兼容** | 通过 `msSaveBlob` 分支支持 IE/Edge Legacy |

---

## 8. 错误码速查表

| HTTP 状态码 | 触发条件 | 处理方式 | 是否跳转 |
|------------|---------|---------|---------|
| **400** | 参数校验失败 | `ZyNotification.error` + reject | ❌ |
| **401** — Token 过期 | `message === 'Token不存在或已过期'` | `router.replace('/')` + 弹窗 + reject | ✅ 跳 `/` |
| **401** — 其他 | 权限不足 / temptoken 无效等 | `ZyNotification.error` + reject | ❌ |
| **404** | 接口不存在 | `ZyNotification.error` + reject | ❌ |
| **500** | 服务器内部错误 | `ZyNotification.error` + reject | ❌ |
| **其他** | 未知错误码 | `ZyNotification.error('服务器响应错误')` | ❌ |
| **无响应** | 网络断开 / 超时 | `ZyNotification.error('请求未收到响应')` | ❌ |
| **请求配置错误** | Axios 内部错误 | `ZyNotification.error('请求配置出错')` | ❌ |
