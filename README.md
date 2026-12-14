# dujiao-next + 插件市场

**已经在使用官方 [Dujiao-Next](https://github.com/dujiao-next/dujiao-next)？** 在现有站点加装 AppStore 并完成接入后，就能直接在后台浏览、安装和启用插件市场中的兼容插件。主站继续使用官方镜像，无需为每个插件修改源码或重新打包。

## 使用、开发与共享插件

- **直接使用**：想换店铺主题、扩展后台功能或接入机器人？在插件市场选好插件，按提示完成配置并启用。后续更新和停用也在后台操作。
- **自行开发**：市场里暂时没有合适的插件时，可以按[插件开发规范](#插件开发规范)编写自己的扩展，先在自己的站点使用。
- **分享给社区**：把通用功能打包发布到 npm，分享包名、版本和使用说明。其他站长可以通过 AppStore 的 npm 入口直接安装，无需等待市场收录。

> **当前进度**　公开仓库尚未包含完整的 `plugins/` 目录。下文说明开发版采用的架构、接入方式和贡献规范。仅克隆当前公开分支还不能启动插件市场。

## 三部分如何独立更新

| 组件 | 职责 | 更新方式 |
| --- | --- | --- |
| 官方主站 | 用户前台、管理后台、订单与核心 API | 选择官方镜像标签，按上游说明升级主站 |
| AppStore | 代理请求、加载扩展、管理插件和配置 | 单独更新 AppStore 镜像，保留持久化目录 |
| 业务插件 | 主题、后台工具、机器人、隧道等 | 按插件更新 npm 包或服务镜像 |

`plugins/dujiao` 将主站 Compose、AppStore 和网络配置合并启动。AppStore 容器内的 Nginx 接收网站请求，将主站流量转发到官方服务，将插件管理请求交给内部 Node API。

访问管理后台时，网关注入 `/plugins/loader.js`。访问用户前台时，注入 `/plugins/public-loader.js`。加载器根据启用状态和页面范围加载资源。插件文件保留在各自目录，官方镜像内的页面和程序文件保持原样。

**升级主站前**，备份数据库、站点配置和插件数据，记录当前镜像标签。升级后检查登录、下单、后台插件入口和前台主题。上游调整页面结构或 API 时，依赖这些接口的插件可能需要适配。可先禁用受影响的插件，再单独更新。

## 如何选择插件类型

| 类型 | 适用场景 | 运行方式 |
| --- | --- | --- |
| `npm-static` | 店铺主题、系统强化、仪表盘、独立配置页 | AppStore 托管 JS、CSS 和 HTML，通过注册表启停，无需额外容器 |
| `npm-container` | 需要 Node.js 后端的接口或任务 | VPS 上由 AppStore 生成 Dockerfile、Compose 和生命周期脚本 |
| 自带 Compose 的容器插件 | Telegram Bot、Cloudflare Tunnel 等独立服务 | 插件提供服务编排、数据卷、健康检查与启停脚本 |

Railway 托管环境需要为后端服务提供可部署的远程镜像。仅上传 npm 源码包无法启动该服务。

## 接入插件市场

以下命令适用于已取得完整插件包的 Docker Compose 部署。先按上游说明配置主站和数据库，再将整个 `plugins/` 放入主站项目根目录。校验命令需要本机安装 Node.js。

```bash
chmod +x plugins/dujiao
./plugins/dujiao plugin validate
./plugins/dujiao plugin apply
./plugins/dujiao plugin command ps
```

如果主站使用 `docker-compose.postgres.yml` 或 `docker-compose.sqlite.yml`，请先将环境变量 `DUJIAO_COMPOSE_FILE` 设为实际文件名。接入后，将域名反向代理指向 AppStore 网关入口，直接访问主站容器会绕过插件加载器。

在后台插件市场选择插件，或通过 npm 安装入口指定包名和版本。确认来源、权限与兼容范围后再启用。AppStore 下载指定版本的压缩包，核对 Registry 提供的 SHA-512 完整性信息，并将资源整理到插件目录。安装第三方 npm 插件无需先上架市场目录。

## 插件开发规范

### 目录与清单

| 路径 | 约定 |
| --- | --- |
| `plugins/plugin.schema.json` | 插件清单校验规则 |
| `plugins/<id>/plugin.json` | 声明标识、版本、兼容范围、入口和权限 |
| `plugins/<id>/public/` | 发布给浏览器的脚本、样式、图标和配置页 |
| `plugins/<id>/package.json` | npm 包名、版本、发布文件和 `dujiaoPlugin` 元数据 |
| `plugins/<id>/docker-compose.yml`、`hooks/` | 自带容器的插件提供服务定义和生命周期脚本 |
| `plugins/<id>/.env.example` | 配置示例，仅列变量和安全占位值 |

插件 ID 仅使用小写字母、数字和短横线，与目录名保持一致。清单中的路径使用插件目录内的相对路径。不得将代码复制到主站目录，或要求商户手动修改官方镜像。按需声明权限，密钥只保存在服务端。

### 前后台入口与配置页

以一个仅在店铺前台生效的主题为例，以下是 `plugin.json` 的局部配置。完整清单还需填写名称、版本、图标、兼容范围和权限等字段。

```json
{
  "runtime": { "type": "npm-static", "publicRoot": "public" },
  "entrypoints": {
    "config": { "path": "public/config.html" },
    "publicContexts": ["store"],
    "public": {
      "scripts": ["public/theme.js"],
      "styles": ["public/theme.css"]
    }
  }
}
```

- `store` 代表用户前台，`admin` 代表管理后台。两端共用时填入两个值。未声明范围的公共脚本默认只在后台加载。
- 配置页由 AppStore 提供插件 ID、主题和同源配置上下文。保存后应能重新读取配置，插件更新后应保留商户设置。
- 样式限定在插件作用域内，重复加载时避免重复注册事件。公开接口只返回展示所需字段。

### 生命周期与数据

1. **安装**时检查环境、依赖和配置，等待管理员启用。
2. **启用**时注册静态资源。容器插件还需执行迁移、启动服务并检查健康状态。
3. **禁用**时撤销注册、停止相关服务，保留配置与业务数据。
4. **卸载**前先禁用。默认保留业务数据，仅在管理员明确选择清理时删除。

分别记录安装、启用、运行和健康状态，同时保留版本与最近错误。静态插件无需 Shell 脚本。容器插件只执行包内清单声明的钩子，禁止执行市场元数据传入的任意命令。

## npm 打包与自动发布

开发版的「系统强化」插件使用独立 npm 包 `@etspress/system-enhancement`。新增 npm 插件时，可沿用以下发布流程。

1. **限定发布内容**。在 `package.json` 中用 `files` 指定 `plugin.json` 和 `public/`，保持包版本、`dujiaoPlugin.version` 和清单版本一致。运行 `npm pack --dry-run` 检查文件列表，排除密钥、运行数据和本地配置。
2. **按目录触发**。为插件配置独立 GitHub Actions 工作流。推送到 `main` 且命中对应目录时，才触发该插件的发布检查。仅修改根目录 README 不会命中以下规则。

```yaml
on:
  push:
    branches: [main]
    paths:
      - 'plugins/system-enhancement/**'
```

3. **校验与定版**。系统强化的发布脚本先检查 JS 和压缩包。源码版本高于 npm 最新版本时采用源码版本。否则按线上版本重新打包并比对完整性，内容相同则跳过，内容变化则递增补丁版本。版本调整仅发生在 CI 工作区。
4. **发布与验收**。发布已校验的压缩包，再从 AppStore 安装指定版本。检查首次安装、配置保存、覆盖更新、禁用和卸载。AppStore 镜像构建与插件 npm 发布分别执行。

## 分支与上游同步

- [main](https://github.com/cnmbdb/dujiao-next/tree/main) 是插件市场版的默认开发分支。
- [fork](https://github.com/cnmbdb/dujiao-next/tree/fork) 通过[同步工作流](https://github.com/cnmbdb/dujiao-next/actions/workflows/sync-upstream-fork.yml)每小时检查上游 `main`，仅允许快进更新。历史分叉时停止，等待人工检查。

分支同步只更新 Git 源码。它不会自动合并到 `main`，也不会替换已部署的主站镜像。
