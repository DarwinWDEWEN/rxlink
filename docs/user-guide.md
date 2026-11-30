# rxlink 短链系统 · 使用手册

> 面向**使用控制台的人**：怎么建短链、怎么看统计、标签/域名/跳转规则怎么用、遇到问题怎么办。
> 部署与运维不在本文范围，见 [README.zh-CN.md](../README.zh-CN.md) 与 [docs/runbook.md](runbook.md)。
>
> 文中的全部截图都来自一个**本地自建的演示实例**（域名 `example.com`、9 条演示短链、190 条访问记录），
> 因此不含任何真实业务数据或内部环境信息。复现方式见[附录 B](#附录-b本地复现演示环境)。

**目录**

- [一、5 分钟上手](#一5-分钟上手)
- [二、界面总览](#二界面总览)
- [三、功能详解](#三功能详解)
- [四、已知限制与注意事项](#四已知限制与注意事项)
- [附录 A：功能速查表](#附录-a功能速查表)
- [附录 B：本地复现演示环境](#附录-b本地复现演示环境)

---

## 一、5 分钟上手

### 第 1 步：拿到 API 密钥

控制台的每一步操作都要用 API 密钥鉴权。密钥明文**只打印一次**，服务端只存它的 sha256。

```bash
nvm use 24
bash scripts/new-api-key.sh <名称>          # 可选过期时间：--expires-at 2027-01-01T00:00:00Z
```

### 第 2 步：把实例加进控制台

打开控制台，首页会提示你「添加服务器」。

![欢迎页](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/01-welcome.png)

点「添加服务器」，填三项：

| 字段 | 填什么 | 说明 |
|---|---|---|
| 名称 | 任意显示名 | 例如「生产环境」，只在本机浏览器里保存 |
| URL | `https://<你的 Supabase 项目>/functions/v1/compat` | 兼容层入口，**不要带 `/rest/v3`**，控制台会自己拼 |
| API 密钥 | 第 1 步打印的 `rxl_…` 明文 | 等同于密码，泄漏后请重新生成 |

![添加服务器](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/02-add-server.png)

保存后控制台会立刻握手（读 `/rest/v3/health`），页脚显示 `服务器：v5.1.0` 即表示连接成功。

> 密钥与服务器列表都存在**浏览器本地**（localStorage），换浏览器/换设备要重新添加一次；
> 「服务器」菜单里可以导出/导入服务器配置。

### 第 3 步：创建第一条短链

左侧「创建短链」，填入长链接即可；短码留空则自动生成。

![创建短链](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/05-create-short-url.png)

保存后会立刻出现在「短链列表」里，格式是 `https://<短链域名>/<短码>`。

### 第 4 步：把链接发出去，然后看统计

访问过短链之后，「访问统计」里就能看到时间曲线、地区、浏览器与操作系统分布，逐条明细也可以导出 CSV。

![短链访问统计](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/09-short-url-visits.png)

---

## 二、界面总览

![概览](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/03-overview.png)

控制台是 [shlink-web-client](https://github.com/shlinkio/shlink-web-client) v4.9.0 的官方前端（vendored 后做了中文化与品牌替换）。选好服务器后，左侧固定四个主入口：

| 入口 | 能做什么 |
|---|---|
| **概览** | 全站访问量、孤儿访问数、短链数、标签数；右侧是快速建链表单与「最近创建的链接」 |
| **短链列表** | 搜索、筛选（标签/域名/有效期/排除条件）、排序、分页、导出 CSV、批量删除 |
| **创建短链** | 独立建链页，支持自定义短码、标签、有效期、最多访问次数等高级选项 |
| **管理标签** | 新建/改名/删除标签，查看每个标签的短链数与访问量 |
| **管理域名** | 查看已接入的短链域名与三类兜底跳转（基础路径 / 404 / 非法短码） |

顶部菜单只有两项：**设置**（客户端本地偏好）与**服务器**（多实例切换/管理）。

---

## 三、功能详解

### 3.1 短链列表

![短链列表](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/04-short-url-list.png)

每一行是一条短链，列依次是：创建时间、短链（可一键复制）、标题 / 长链接、标签、访问量、状态。

常用操作都收在行尾的「⋮」菜单里：

| 菜单项 | 作用 |
|---|---|
| 访问统计 | 打开该短链的访问统计页 |
| 对比访问 | 把这条短链加入**对比集合**（最多 5 条），在列表页顶部会出现对比栏 |
| 编辑短链 | 改标题、长链接、标签、有效期、访问上限、是否可被搜索引擎抓取 |
| 管理跳转规则 | 为该短链配置条件跳转（见 3.6） |
| 二维码 | 生成并下载该短链的二维码（见 3.7） |
| 删除短链 | 删除该短链及其跳转规则 |

列表顶部的筛选器可以组合使用：搜索框（标题/长链接/短码）、「全部短链 / 有标签 / 无标签」、「全部域名」，以及「更多」里的有效期、最大访问次数、创建时间区间、排序方式。筛选结果可导出为 CSV。

> **状态图标**：✓ 表示该短链当前可正常跳转；红色叉号表示已过期或超过访问上限——例如演示数据里的「黑五促销（已结束）」。

### 3.2 编辑短链

![编辑短链](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/08-edit-short-url.png)

可编辑项与创建时一致：长链接、标题、自定义短码、标签、有效期（起止时间）、最多访问次数、是否转发查询参数、是否允许搜索引擎抓取。

> 修改长链接后新流量立即走新目标；历史访问数据不会丢失。
> 修改短码等同于新建一条短链（旧短码会 404），请谨慎。

### 3.3 访问统计（单条短链）

![访问统计](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/09-short-url-visits.png)

页面顶部是这条短链的访问总数、创建时间与标题，下方有四个视图：

| 视图 | 内容 |
|---|---|
| **按时间** | 访问趋势折线图，可按天/小时/周分组，也能展开成热力图 |
| **按上下文** | 浏览器、操作系统、设备类型、来源引荐的占比 |
| **按位置** | 国家 / 地区 / 城市的分布（地理富化后的结果） |
| **列表** | 逐条明细：日期、国家/地区、城市、浏览器、操作系统、来源、访问的 URL |

右上角的时间范围默认「最近 30 天」，可切换到其他区间；「导出」可把当前结果导出 CSV；「选项」里可以排除 bot 流量。

> 明细里的 IP **不会显示**——原始 IP 在地理富化完成后即被清空，库里最多保留 7 天。

### 3.4 孤儿访问

![孤儿访问](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/12-orphan-visits.png)

「孤儿访问」指**没有命中任何短链**的访问，分三类：

| 类型 | 含义 | 典型场景 |
|---|---|---|
| `base_url` | 访问了域名根路径（没带短码） | 用户手输域名 |
| `invalid_short_url` | 短码格式非法 | 爬虫乱扫 |
| `regular_404` | 短码格式合法但不存在 | 链接被删了、旧物料没下架 |

这是发现**死链**和**扫描行为**最直接的入口。侧栏「访问」与「孤儿访问」两个入口带的数字就是这两个计数。

### 3.5 全部访问明细

![非孤儿访问](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/11-non-orphan-visits.png)

所有命中短链的访问都在这里，视图与短链访问统计一致（按时间 / 按上下文 / 按位置 / 列表）。区别是这里能看到**全部短链**的流量，适合排查整体流量结构。

### 3.6 对比访问

![对比访问](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/13-compare-visits.png)

把多条短链放在同一张图里比较。在短链列表里对每条短链点「对比访问」把它们加入对比集合（最多 5 条），
点顶部的「对比（N/5）」进入本页。

同一批短链之间还能按**标签**（`/tag/<标签>/visits`）和**域名**（`/domain/<域名>/visits`）维度看访问明细，
适合回答「这次活动带来的流量在哪个渠道涨得最多」这类问题。

![标签访问](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/14-tag-visits.png)

按标签聚合的访问明细：这里看的是「活动」这个标签下所有短链（`summer-promo`、`black-friday`、`limited-dl`）的访问。

![域名访问](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/15-domain-visits.png)

按域名聚合的访问明细：这里看的是 `go.example.com` 这个域名下所有短链的访问。

### 3.7 跳转规则

![跳转规则](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/10-redirect-rules.png)

跳转规则让同一条短链**按条件跳到不同目标**，支持 11 种条件类型：设备、浏览器、语言、查询参数、IP 归属地、地理位置、日期等，可叠加判断、设置优先级。

典型用法：同一个短码，iOS 用户进 App 下载页、Android 用户进应用商店、其他设备进网页版。

### 3.8 二维码

![二维码](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/19-qr-code.png)

在短链列表的行尾菜单里点「二维码」，可实时调整尺寸、边距、纠错级别、前景/背景色，加 logo，然后下载 PNG/SVG。适合放进海报、展架、物料。

### 3.9 标签

![管理标签](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/06-manage-tags.png)

标签是给短链分组用的，可新建、改名、删除，列表里能看到每个标签下的短链数与访问量。
点标签可进入该标签下的短链与访问明细（`/tag/<标签>/visits`）。

### 3.10 域名

![管理域名](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/07-manage-domains.png)

域名列表展示每个已接入的短链域名及其三类兜底跳转规则：

| 列 | 含义 |
|---|---|
| 基础路径跳转 | 访问域名根路径（如 `https://example.com/`）时跳到哪里 |
| 常规 404 跳转 | 短码不存在时跳到哪里 |
| 非法短链跳转 | 短码格式非法时跳到哪里 |

### 3.11 设置

![设置](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/16-settings.png)

设置分五个标签页：**常规**（深色主题、实时更新）、**短链**（列表默认排序、短码长度等）、**访问**、**标签**、**二维码**（默认尺寸与配色）。

这些偏好只保存在**当前浏览器**本地，不影响服务端。

### 3.12 服务器管理

![管理服务器](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/17-manage-servers.png)

右上角「服务器」菜单可以管理多个实例：新增、编辑、删除、切换当前实例，还能把配置导出/导入为文件，方便在多台设备间同步。

### 3.13 找不到页面时

![404](https://gcore.jsdelivr.net/gh/DarwinWDEWEN/rxlink@main/docs/user-guide/assets/18-not-found.png)

访问不存在的路径会回到首页——这是控制台的默认行为，不是故障。

---

## 四、已知限制与注意事项

| 现象 | 说明 | 处理 |
|---|---|---|
| 「管理域名」里域名右侧显示红色叉号 | 域名维度的健康检查端点返回 404，属已知限制，**不代表域名不可用** | 忽略该图标；短链本身能正常跳转即可 |
| 设置里的「实时更新」状态是「处理中」 | Mercure 实时推送端点未实现，页面实际以**轮询**刷新 | 正常现象，不影响数据准确性 |
| 访问明细里看不到 IP | 隐私设计：原始 IP 富化后立即清空，硬上限 7 天 | 需要 IP 请走服务端自有日志 |
| 界面是中文，但 `npm start` 开发模式是英文 | 汉化是**构建期**字面量替换（vite 插件 `apply: 'build'`） | 跑 `npm run build` 后用 `npm run preview` 看中文版 |
| 国家/地区名是中文，浏览器名与系统名保留英文 | 国家名走内置字典翻译，浏览器/系统名不做翻译 | 无需处理 |
| 短链状态图标变红 | 短链已过期或超过最大访问次数 | 编辑有效期或访问上限，或新建短链 |

---

## 附录 A：功能速查表

| 页面 | 路由 | 说明 |
|---|---|---|
| 概览 | `/overview` | 汇总 + 快速建链 |
| 短链列表 | `/list-short-urls/:page` | 筛选、排序、导出、批量操作 |
| 创建短链 | `/create-short-url` | 建链 |
| 编辑短链 | `/short-code/:shortCode/edit` | 改链 |
| 单链访问统计 | `/short-code/:shortCode/visits` | 趋势 / 上下文 / 位置 / 列表 |
| 单链跳转规则 | `/short-code/:shortCode/redirect-rules` | 条件跳转 |
| 全部访问 | `/non-orphan-visits` | 命中短链的访问 |
| 孤儿访问 | `/orphan-visits` | 未命中短链的访问 |
| 对比访问 | `/short-urls/compare-visits` | 多条短链同图比较 |
| 标签访问 | `/tag/:tag/visits` | 按标签看访问 |
| 域名访问 | `/domain/:domain/visits` | 按域名看访问 |
| 管理标签 | `/manage-tags` | 标签增删改 |
| 管理域名 | `/manage-domains` | 域名与兜底跳转 |
| 设置 | `/settings/*` | 客户端本地偏好 |
| 管理服务器 | `/manage-servers` | 多实例管理 |

---

## 附录 B：本地复现演示环境

本文截图的拍摄环境（全部在本机，无外网依赖）：

```bash
# 1) 数据库：Postgres 17 容器，按序重放 21 个迁移
docker run -d --name rxlink-pg -e POSTGRES_PASSWORD=postgres \
  -p 54329:5432 ghcr.io/supabase/postgres:17.6.1.095
for f in supabase/migrations/*.sql; do
  docker exec -i rxlink-pg psql -U postgres -d postgres -q -v ON_ERROR_STOP=1 -f - < "$f"
done

# 2) PostgREST：把 /rest/v1/* 暴露成 RPC 端点
docker run -d --name rxlink-pgrst -p 54331:3000 \
  -e PGRST_DB_URI=postgres://postgres:postgres@rxlink-pg:5432/postgres \
  -e PGRST_DB_SCHEMAS=public -e PGRST_DB_ANON_ROLE=service_role \
  -e PGRST_JWT_SECRET=<本地随机串> postgrest/postgrest:v14.5

# 3) 兼容层（Deno）：读 SUPABASE_URL / SUPABASE_SERVICE_ROLE_KEY
SUPABASE_URL=http://127.0.0.1:<proxy-port> \
SUPABASE_SERVICE_ROLE_KEY=<本地 JWT> \
  deno run --allow-net --allow-env supabase/functions/compat/index.ts

# 4) 控制台：构建（汉化在构建期生效）后预览
cd shlink-web-client && npm run build && npm run preview -- --port 3000
```

然后在控制台里添加服务器（URL 指向兼容层的 `http://127.0.0.1:8000`，密钥为演示密钥），
灌入演示数据后即可看到本文中的界面。

> 生产部署不需要 PostgREST 与本地代理：兼容层直接连 Supabase 自带的 PostgREST 网关即可，
> 详见 [README.zh-CN.md 的「自行部署」章节](../README.zh-CN.md#自行部署私有化)。
