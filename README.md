# FODI

Fast OneDrive Index / FODI，无需服务器的 OneDrive 快速列表程序

## 预览

- [DEMO](https://logi.im/fodi.html)

## 功能

- 指定展示路径
- 特定文件夹加密
- 无需服务器免费部署
- 基本文本、图片、音视频和 Office 三件套预览

## 缺点

- 功能简单，界面简陋
- 不支持巨硬家的 IE 和 UWP 版 EDGE 浏览器

## 部署

### 一键部署

> [!CAUTION]
> Supported only for personal accounts; use alternatives for other types account. Creating your own app is recommended.<br>
> 仅支持个人版，其他版本请使用替代部署方案，建议自行创建应用。

1. [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/vcheckzen/FODI)
2. 访问域名加上 `/deployfodi`

> [!NOTE]
> 更新仓库后需获取 [kv_namespaces id](https://dash.cloudflare.com/?to=/:account/workers/kv/namespaces) 填入 `wrangler.jsonc`

### 在线导入

1. [把项目导入到自己 Github 的私有仓库](https://docs.github.com/en/migrations/importing-source-code/using-github-importer/importing-a-repository-with-github-importer#importing-a-repository-with-github-importer)
2. 编辑 `wrangler.jsonc` 并提交修改
3. [从 Cloudflare 控制台导入你的 Github 仓库](https://dash.cloudflare.com/?to=/:account/workers-and-pages/create)

<details>
    <summary>或者</summary>

### 命令推送

```sh
git clone https://github.com/vcheckzen/FODI.git
cd FODI
# edit wrangler.jsonc, then
npm i wrangler
npm run deploy
# webdav config
npx wrangler secret put USERNAME
npx wrangler secret put PASSWORD
```

</details>

### EdgeOne 加速

[![使用 EdgeOne Pages 部署](https://cdnstatic.tencentcs.com/edgeone/pages/deploy.svg)](https://edgeone.ai/pages/new?repository-url=https%3A%2F%2Fgithub.com%2Fvcheckzen%2FFODI%2Ftree%2Fmaster%2Ffront-end)

<details>
    <summary>其它事项</summary>

## 配置

### 加密

- 方式 1：在自定义的密码文件中填入 sha256 后的哈希值
- 方式 2：环境变量 `PASSWORD` 的值

### WEBDAV

- 账号密码设置: 在 **变量和机密** 设置 **秘钥**，变量名为 `USERNAME` 与 `PASSWORD`
- 文件上传限制: FreePlan 100MB, BusinessPlan 200MB, EnterprisePlan 500MB

### 预览

- pdf: 如果需要使用本地 pdf 预览，请前往 [PDF.js](https://mozilla.github.io/pdf.js/) 下载文件并解压命名为 `pdfjs` ，注释掉 `viewer.mjs` 的 `fileOrigin !== viewerOrigin` 条件，并修改 `//mozilla.github.io/pdf.js/web/viewer.html?file=`
- markdown: 网页在 `Optional Markdown extensions` 可选择是否启用 github alert 与 katex 格式

### 下载

- 通过 `PROXY_KEYWORD` 访问可让 worker 代理
- 访问 `https://example.com/a.html?format=` 可添加转换的目标格式，[支持转换格式](https://learn.microsoft.com/zh-cn/onedrive/developer/rest-api/api/driveitem_get_content_format?view=odsp-graph-online#format-options)

### 参数

1. `path`: 前端（非特别注明皆为后端），前端起始目录
2. `token`: 访问令牌，格式为 HMAC-SHA256 后的 `path,ts,te`
3. `ts`: 访问令牌可选参数，token 权限，`download,refresh,list,upload,children,recursive`， 不填默认下载
4. `te`: 访问令牌可选参数，token 失效日期，格式为 uninx timestamp (单位 s)， 不填默认永久
5. `tb`: 访问令牌可选参数，token 作用起始目录，搭配 `recursive` 权限使用
6. `format`: 下载时转换源文件为format格式，[支持格式](#下载)
7. `file`: 下载文件地址，`/a/a.txt`

> 例: 想下载/Abc/a.txt，密码为 123456，路径 /Abc，过期时间 1735660800(2025-01-01 00:00:00)
> `/Abc,download,1735660800` 经 HMAC-SHA256 得到 `https://example.com/Abc/a.txt?token=b5b0b5e80533c614dc78b968685d3467f93e63a6e596cb12ffce6ff38007e034&te=1735660800&format=pdf`

## 开发

```sh
pnpm i
# edit wrangler.jsonc, then
npm run type
npm run dev
```

## 更新

### 2025.01.08 (Fork 分支: image-hosting-optimizations)

图床场景优化，修改位于 `back-end-cf/` 目录：

- **MIME 类型自动识别** (`services/fileMethods.ts`): 根据文件扩展名设置正确的 Content-Type（支持 jpg/png/gif/webp/svg/ico/pdf/mp4/webm/mp3/wav）
- **长缓存支持** (`services/fileMethods.ts`): 为静态资源设置 1 年缓存（Cache-Control: max-age=31536000）
- **始终代理模式** (`handlers/get-handler.ts`): 所有 GET 请求使用代理模式，确保 MIME 和缓存设置生效
- **HEAD 请求支持** (`handlers/request-handler.ts`): HEAD 请求走 GET 处理逻辑，避免被路由到 WebDAV

#### 关于代理模式

下载文件有两种模式：

| 模式 | 流程 | 特点 |
|------|------|------|
| **直接模式 (redirect)** | Worker → 302 重定向 → 浏览器直接从 OneDrive 下载 | 不消耗流量，但无法控制响应头 |
| **代理模式 (stream)** | Worker → fetch OneDrive → 转发给浏览器 | 消耗流量，但可以控制响应头 |

图床场景需要代理模式的原因：
- 直接模式下，OneDrive 返回的 Content-Type 可能不正确，且没有长缓存头
- 代理模式下，可以设置正确的 MIME 类型和 1 年缓存头

代价：会消耗 Cloudflare Worker 的请求配额（免费版每天 100,000 次请求）

### 2025.02.12

- 实现部分 Webdav 功能（列表，上传，下载，复制，移动）

### 2024.09.15

- 支持上传（在上传目录创建 `.upload` 文件）

</details>
