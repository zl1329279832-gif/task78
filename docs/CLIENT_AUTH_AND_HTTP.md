# CLIENT 权限与请求层开发者文档

> 源码位置：`CLIENT/src/libs/util.menu.js`、`CLIENT/src/libs/util.strotage.js`、`CLIENT/src/api/server.js`

---

## 目录

1. [存储层：Key 前缀策略](#1-存储层key-前缀策略)
2. [动态菜单：filterAsyncRouter 裁剪规则](#2-动态菜单filterasyncrouter-裁剪规则)
3. [请求层：Token / TempToken 分工与 401 跳转](#3-请求层token--temptoken-分工与-401-跳转)
4. [文件导出：downloadFile 拦截器链路](#4-文件导出downloadfile-拦截器链路)
5. [权限判断决策树](#5-权限判断决策树)

---

## 1. 存储层：Key 前缀策略

**文件**：`CLIENT/src/libs/util.strotage.js`

所有本地持久化数据统一使用 `localStorage`，key 均带有 **项目名 + 版本号** 前缀，以实现多版本 / 多实例隔离。

### 1.1 前缀生成规则

```
{VITE_APP_WEB_TITLE}-{VITE_APP_WEB_VERSION}-{key}
```

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `VITE_APP_WEB_TITLE` | `zyadmin` | 项目标识 |
| `VITE_APP_WEB_VERSION` | `1.0.0` | 当前版本号 |

示例：存储 `perms` 时，实际 localStorage key 为 `zyadmin-1.0.0-perms`。

### 1.2 普通数据 API

| 方法 | 说明 |
|---|---|
| `set(key, value)` | 存储数据，对象/数组自动 `JSON.stringify` |
| `get(key)` | 读取数据，自动尝试 `JSON.parse`，失败则返回原始字符串 |
| `remove(key)` | 删除指定 key |
| `clear()` | **仅清除**当前前缀 (`{t}-{v}-`) 匹配的所有 key，不影响其他应用/版本数据 |

### 1.3 系统数据 API

系统数据固定存储在 `{t}-{v}-sys` 这一个 key 下，以对象/数组形式累积：

| 方法 | 说明 |
|---|---|
| `sysSet(value)` | 若已有数据为数组则 `push`，为对象则 `merge`（浅合并），无数据则直接初始化 |
| `sysGet()` | 读取并解析 `sys` key |
| `sysRemove()` | 删除 `sys` key |

### 1.4 权限相关的存储 Key 一览

| Key | 类型 | 写入时机 | 消费方 |
|---|---|---|---|
| `token` | `string` | 登录成功后写入 | `server.js` 请求拦截器 → `authorization` 请求头 |
| `tempToken` | `string` | 匿名操作（如点赞）后端返回时写入 | `server.js` 请求拦截器 → `temptoken` 请求头 |
| `perms` | `string[]` | 登录成功后写入权限标识列表 | `util.menu.js` 菜单裁剪 / `util.common.js#hasPerms` 按钮级鉴权 |

---

## 2. 动态菜单：filterAsyncRouter 裁剪规则

**文件**：`CLIENT/src/libs/util.menu.js`

### 2.1 整体流程

`menuList()` 函数在渲染侧边栏时调用，执行步骤：

1. 从 Vue Router 实例取 **第一级路由的 children**（即 `frameIn[0].children`），过滤掉 `hidden === true` 的路由。
2. 从 localStorage 读取 `perms`（权限标识数组）。
3. **空权限保护**：若 `perms` 为空数组，调用 `dbUtils.clear()` 清除所有缓存并跳转到 `/login`。
4. **超级权限快通道**：若 `perms` 包含 `'*'`，直接返回全部路由，不做裁剪。
5. 否则调用 `filterAsyncRouter(routes, perms)` 递归裁剪。

### 2.2 filterAsyncRouter 递归规则

```
filterAsyncRouter(routes, perms) → filteredRoutes
```

对每一个路由 `route`：

| 条件 | 处理 |
|---|---|
| `route.hidden === true` | **跳过**，不进入结果集 |
| `route.hidden !== true` 且 **有 children** | 递归调用 `filterAsyncRouter(children, perms)`；若递归后 children 非空则保留父路由，否则整枝剪掉 |
| `route.hidden !== true` 且 **无 children** | 调用 `hasPermission(perms, route)` 判断 |

### 2.3 hasPermission 判定逻辑

```js
hasPermission(perms, route)
```

- 若路由定义了 `route.meta.perms`（数组），则取用户权限列表与路由权限列表的**交集**——只要有一项匹配即返回 `true`。
- 若路由**未定义** `meta.perms`，**默认放行**（返回 `true`）。

### 2.4 按钮级鉴权：hasPerms

`CLIENT/src/libs/util.common.js` 导出的 `hasPerms(permission)` 用于模板中控制按钮/操作的显隐：

```js
hasPerms('sys:user:delete')  // → true / false
```

- 超级权限 `'*'` 直接返回 `true`。
- 否则判断 `perms` 数组是否 `includes` 该标识。

---

## 3. 请求层：Token / TempToken 分工与 401 跳转

**文件**：`CLIENT/src/api/server.js`

### 3.1 Axios 实例

基于 `axios.create` 创建单例 `AxiosService`（构造函数内做了实例缓存），默认超时 5000ms，封装 `get / post / put / delete` 四个方法。

### 3.2 请求拦截器——双 Token 注入

每个请求发出前自动附加两个头：

| 请求头 | 来源 | 用途 |
|---|---|---|
| `authorization` | `dbUtils.get('token')` | **主 Token**，登录后获取，用于后台管理接口鉴权 |
| `temptoken` | `dbUtils.get('tempToken')` | **临时 Token**，匿名用户执行特定操作（如博客点赞）后由后端下发，用于标识匿名会话，防重复操作 |

**TempToken 写入时机**：用户在博客详情页点赞 (`blog_articlesLike`) 成功后，若响应体包含 `res.data.token`，则写入 `dbUtils.set('tempToken', res.data.token)`（见 `PostDetail.vue:145`）。

### 3.3 响应拦截器——401 跳转策略

`handleRequestError` 对 HTTP 错误码统一处理，401 分为两条分支：

| 后端返回 message | 客户端行为 |
|---|---|
| `'Token不存在或已过期'` | `router.replace('/')` 跳转首页（即重新登录），弹出「账号已过期,请重新登录」 |
| 其他 401 message | **不跳转**，仅弹出后端返回的 message（例如 tempToken 无效、权限不足等场景） |

其余错误码处理：

| 状态码 | 行为 |
|---|---|
| 400 | 弹出后端校验失败信息 |
| 404 | 弹出「资源不存在」 |
| 500 | 弹出「服务器内部错误」 |
| 无响应 | 弹出「请求未收到响应」 |
| 配置错误 | 弹出「请求配置出错」 |

### 3.4 Token vs TempToken 分工总结

```
┌─────────────────────────────────────────────────────────┐
│                     请求拦截器                            │
│                                                         │
│  authorization ← token     (登录用户主凭证)               │
│  temptoken     ← tempToken (匿名用户临时凭证)             │
│                                                         │
│  两者同时附加到每个请求头中，后端按需选择校验哪一个            │
└─────────────────────────────────────────────────────────┘

Token：      登录 → 后端签发 → 存 localStorage → 所有请求携带 → 过期触发 401 跳转
TempToken：  匿名操作 → 后端按需签发 → 存 localStorage → 所有请求携带 → 过期仅弹提示不跳转
```

---

## 4. 文件导出：downloadFile 拦截器链路

**文件**：`CLIENT/src/api/server.js`

文件导出/下载功能通过响应拦截器自动识别并处理，**调用方无需手动处理 Blob**。

### 4.1 链路总览

```
API 模块调用                   请求拦截器              服务端               响应拦截器                  downloadFile
     │                            │                    │                     │                           │
     │  service.post(url,         │  附加 token /       │                     │  检查 content-type        │
     │    data, null, 'blob')     │  temptoken          │                     │                           │
     │ ──────────────────────────►│ ──────────────────► │ ── 返回二进制流 ──► │                           │
     │                            │                    │                     │  是 octet-stream           │
     │                            │                    │                     │  或 xlsx ?                 │
     │                            │                    │                     │  ───── 是 ──────────────►  │
     │                            │                    │                     │                           │  1. 创建 Blob URL
     │                            │                    │                     │                           │  2. 读取 x-filename
     │                            │                    │                     │                           │  3. 创建 <a> 触发下载
     │                            │                    │                     │                           │  4. 清理 URL
     │                            │                    │                     │  ───── 否 ──────►         │
     │                            │                    │                     │  resolve(response.data)    │
     │◄─────────────────────────── Promise ─────────────────────────────────│                           │
```

### 4.2 触发条件

响应拦截器检查 `response.headers['content-type']`，满足以下任一值时进入下载分支：

- `application/octet-stream` — 通用二进制流
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` — Excel (.xlsx)

### 4.3 downloadFile 处理步骤

```js
const downloadFile = (response) => { ... }
```

1. **创建 Blob URL**：`window.URL.createObjectURL(new Blob([response.data]))`
2. **提取文件名**：从响应头 `x-filename` 读取（需后端设置 `Content-Disposition` 或自定义头），使用 `decodeURIComponent` 解码。
3. **二次 GET 请求**：对 Blob URL 发起 `axios.get(url, { responseType: 'blob' })` 获取最终二进制数据。
4. **触发浏览器下载**：
   - **IE 兼容**：使用 `window.navigator.msSaveBlob(blob, filename)`。
   - **现代浏览器**：动态创建 `<a>` 元素，设置 `href` 和 `download` 属性，模拟点击后清理。

### 4.4 API 模块调用约定

导出类接口**必须**在调用时指定 `responseType: 'blob'`，否则 Axios 会将二进制数据当做文本解析导致文件损坏：

```js
// CLIENT/src/api/modules/api.users_opt_logs.js
export const users_opt_logsExport = (data) => {
    return service.post('/v1/sys/users_opt_logs/export', data, null, 'blob')
    //                                                              ^^^^
    //                                              第四参数传入 responseType
}
```

`AxiosService.post` 签名：`post(url, data, params, responseType)` — 第四参数直接透传给 Axios config。

### 4.5 后端配合要求

| 要求 | 说明 |
|---|---|
| `Content-Type` | 返回 `application/octet-stream` 或对应 MIME 类型 |
| `x-filename` | 自定义响应头，值为 `encodeURIComponent(文件名)`（含扩展名） |
| CORS `Access-Control-Expose-Headers` | 需暴露 `x-filename`，否则前端无法读取 |

---

## 5. 权限判断决策树

### 5.1 菜单渲染权限决策树

```mermaid
flowchart TD
    A[menuList 被调用] --> B{从 localStorage<br/>读取 perms}
    B --> C{perms 为空?}
    C -->|是| D[dbUtils.clear 清除缓存<br/>跳转 /login]
    C -->|否| E{perms 包含 '*' ?}
    E -->|是| F[返回全部非 hidden 路由<br/>超级管理员快通道]
    E -->|否| G[调用 filterAsyncRouter]

    G --> H{遍历每个 route}
    H --> I{route.hidden?}
    I -->|true| J[跳过该路由]
    I -->|false| K{有 children?}

    K -->|是| L[递归 filterAsyncRouter<br/>裁剪子路由]
    L --> M{裁剪后 children<br/>非空?}
    M -->|是| N[保留父路由]
    M -->|否| O[整枝剪掉]

    K -->|否| P{route.meta.perms<br/>已定义?}
    P -->|否| Q[默认放行 ✅]
    P -->|是| R{用户 perms 与<br/>route.meta.perms<br/>有交集?}
    R -->|是| S[保留 ✅]
    R -->|否| T[剪掉 ❌]
```

### 5.2 HTTP 请求 & 认证完整流程

```mermaid
flowchart TD
    A[业务代码调用<br/>axiosService.get/post/put/delete] --> B[请求拦截器]
    B --> B1[注入 authorization = token]
    B --> B2[注入 temptoken = tempToken]
    B1 & B2 --> C[发送请求到服务端]

    C --> D{服务端响应}
    D -->|2xx| E[响应拦截器]
    D -->|错误| F[handleRequestError]

    E --> G{Content-Type 判断}
    G -->|octet-stream<br/>或 xlsx| H[downloadFile<br/>自动触发下载]
    G -->|JSON / 其他| I[resolve response.data<br/>返回业务数据]

    F --> J{HTTP 状态码}
    J -->|401| K{message ===<br/>'Token不存在或已过期'?}
    K -->|是| L[跳转首页 /<br/>清除登录态]
    K -->|否| M[仅弹出错误提示<br/>不跳转]
    J -->|400| N[弹出参数校验失败]
    J -->|404| O[弹出资源不存在]
    J -->|500| P[弹出服务器内部错误]
    J -->|无响应| Q[弹出请求未收到响应]
```

### 5.3 按钮级权限判断

```mermaid
flowchart TD
    A["hasPerms('sys:xxx:action')"] --> B{perms 包含 '*' ?}
    B -->|是| C[返回 true ✅<br/>超级权限]
    B -->|否| D{perms.includes<br/>该权限标识?}
    D -->|是| E[返回 true ✅]
    D -->|否| F[返回 false ❌]
```

---

## 附录：关键文件索引

| 文件 | 职责 |
|---|---|
| `CLIENT/src/libs/util.strotage.js` | localStorage 封装，统一前缀管理 |
| `CLIENT/src/libs/util.menu.js` | 动态菜单裁剪（`filterAsyncRouter` / `menuList`） |
| `CLIENT/src/libs/util.common.js` | 通用工具（`hasPerms` 按钮级鉴权） |
| `CLIENT/src/api/server.js` | Axios 实例、拦截器、`downloadFile`、错误处理 |
| `CLIENT/src/api/modules/api.*.js` | 各业务模块 API 定义 |
| `CLIENT/src/router/routes.js` | 路由表定义（`meta.perms` / `hidden` 配置处） |
| `CLIENT/src/views/blog/PostDetail.vue` | TempToken 写入场景（点赞） |
