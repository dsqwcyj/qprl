# LinkPilot

LinkPilot 是一个面向技术团队与独立开发者的轻量级外链资源聚合与导航工具。项目定位为“技术决策的起点”，通过结构化分类与简洁的检索体验，帮助用户从海量外部信息中快速定位高质量的技术文档、社区讨论、行业数据与赛事资讯。LinkPilot 不生产内容，而是做信息的精准路由。

项目目标用户包括：需要持续跟踪行业动态的研发负责人、进行技术选型的架构师、参与国际化业务运营的市场人员，以及希望建立个人知识信息流的开发者。LinkPilot 通过可定制的分类体系、只读缓存机制与简洁的只读 API，将零散的浏览器书签转化为团队可共享、可维护、可审计的信息资产。

## 功能概览

- **多级分类导航**：支持无限层级的自定义分类，便于按技术栈、业务域、数据源类型组织链接，满足不同团队的认知模型。

- **全文检索与标签过滤**：基于标题、描述、分类路径与自定义标签进行快速检索，支持多标签组合过滤，在数百个外链中秒级定位目标资源。

- **链接健康状态检查**：每日定时对已收录链接进行可用性探测，自动标记响应超时或状态码异常的资源，避免团队流向死链。

- **外链元数据自动补全**：输入 URL 后自动抓取页面标题、描述与关键图标，减少手动录入成本，并保留原始来源域名以示区分。

- **只读缓存加速**：对高频访问的外链页面内容进行只读文本缓存，降低源站压力，同时提供缓存新鲜度时间戳，便于用户判断信息时效。

- **团队共享与权限分级**：支持只读成员、编辑者、管理员三级权限，允许团队共同维护链接库，并保留完整的操作审计日志。

- **开放 API 与嵌入能力**：提供 RESTful 风格的只读 API，支持将链接列表嵌入内部 Wiki、仪表盘或 CLI 工具，方便与其他内部系统集成。

- **批量导入与导出**：支持从浏览器书签 HTML、CSV 及 JSON 格式批量导入链接，并可导出为 Markdown 表格或结构化 JSON，便于迁移或离线归档。

## 应用场景

- **技术选型调研**：团队在评估消息中间件或数据库方案时，可使用 LinkPilot 快速聚合官方文档、性能对比报告、社区踩坑经验与 Stack Overflow 高频问答，统一入口减少重复搜索。

- **行业赛事与数据追踪**：运营或数据分析人员可通过 LinkPilot 集中管理多个赛事比分平台、实时数据看板与统计网站（如各类球类赛事域名），每日快速查看最新比分与排名，无需记忆多个网址。

- **项目文档外链管理**：研发团队在撰写项目 README 或内部设计文档时，可将依赖的规范、参考实现、工具官网通过 LinkPilot 生成稳定短链或嵌入卡片，保证文档中的引用始终可追溯且可批量更新。

- **新人入职信息指引**：为新成员准备包含公司技术博客、公共镜像源、内部监控面板、日志查询入口等链接的专属分类，配合分类描述与使用建议，缩短新人熟悉基础设施的时间。

- **个人知识信息流构建**：独立开发者或研究者可将每日关注的 GitHub Trending、Hacker News、技术周刊、会议论文预印本站点统一纳入 LinkPilot，配合标签系统形成个人化的信息筛选通道。

## 快速开始

以下步骤适用于 Linux / macOS / Windows WSL2 环境，假设已安装 Git、Node.js 18+ 与 pnpm。

```bash
# 1. 克隆仓库
git clone https://github.com/linkpilot/linkpilot.git
cd linkpilot

# 2. 安装依赖
pnpm install

# 3. 复制环境变量模板并填充必要配置
cp .env.example .env
# 编辑 .env 文件，至少设置 DATABASE_URL 与 JWT_SECRET

# 4. 初始化数据库（默认使用 SQLite，也可切换至 PostgreSQL）
pnpm run db:migrate
pnpm run db:seed

# 5. 启动开发服务器
pnpm run dev
```

访问 http://localhost:3000 即可开始使用。生产环境部署请参考 `docs/deployment.md`。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | 18.x 或 20.x LTS | 运行时环境，推荐使用官方预编译二进制或 nvm 管理 |
| pnpm | 8.x 或 9.x | 包管理器，用于依赖安装与 workspace 管理 |
| SQLite | 3.35+ (内置) | 默认数据库，适合单机或小团队试用，无需额外安装 |
| PostgreSQL | 14+ (可选) | 生产环境推荐，需单独安装并配置连接字符串 |
| Redis | 7.x (可选) | 用于缓存与限流，非必须但建议生产环境启用 |
| Git | 2.30+ | 用于克隆仓库及版本管理 |
| curl / wget | 任意稳定版本 | 用于健康检查脚本及 API 调试 |

## 文档导航

| 层面 | 目录/文件 | 回答的问题 |
|------|----------|-----------|
| 入门指南 | `docs/getting-started.md` | 如何从零开始部署并创建第一个链接分类？如何理解项目核心数据模型？ |
| 配置参考 | `docs/configuration.md` | 所有环境变量、配置文件项的含义是什么？如何调整缓存过期策略与检查频率？ |
| API 手册 | `docs/api-reference.md` | 开放的只读 API 端点有哪些？请求/响应格式为何？如何通过 Token 鉴权？ |
| 运维指南 | `docs/operations.md` | 如何备份数据库？如何迁移从 SQLite 到 PostgreSQL？如何查看审计日志？ |
| 开发指南 | `docs/development.md` | 如何扩展一个新的链接元数据解析器？如何提交代码或编写测试用例？ |
| 常见流程 | `docs/workflows.md` | 如何批量清理失效链接？如何导出为团队 Wiki 表格？如何配置自动同步？ |

## 资源列表

以下为 LinkPilot 项目收录或推荐的外部信息源，按类别整理。所有 URL 均按原始格式原样列出，未做任何协议补全、域名规范化或路径调整。

赛事比分与数据平台

leyuqiuba.cn
quanqiusai.cn
quanqiuqiu.cn
quanqiufen.cn
zuqiulou.cn
zuqiutai.cn

技术社区与参考文档

（此处可扩展添加用户后续提供的技术类链接，当前批次仅包含上述赛事类域名。）

## 项目结构

```
linkpilot/
├── apps/
│   ├── web/                       # 主应用 Next.js 前端与 API 路由
│   │   ├── src/
│   │   │   ├── app/               # Next.js App Router 页面与布局
│   │   │   ├── components/        # 可复用 UI 组件（分类树、链接卡片、搜索栏）
│   │   │   ├── lib/               # 核心逻辑：数据库客户端、缓存封装、健康检查调度
│   │   │   └── types/             # TypeScript 类型定义与 Zod 校验模式
│   │   └── public/                # 静态资源及图标
│   └── worker/                    # 独立 Worker 服务，负责定时健康检查与元数据抓取
│       ├── src/
│       │   ├── checker/           # HTTP 状态码及响应时间探测逻辑
│       │   ├── fetcher/           # 页面标题/描述解析器，支持 Fallback 编码
│       │   └── scheduler/         # 基于 node-cron 的检查任务编排
├── packages/
│   ├── db/                        # 数据库 Schema 定义、迁移脚本与种子数据
│   │   ├── migrations/            # SQLite/PostgreSQL 通用迁移文件
│   │   └── seeds/                 # 初始分类与示例链接数据
│   ├── api-client/                # 供外部使用的 TypeScript/JavaScript SDK
│   └── shared-utils/              # 日志格式化、URL 规范化、重试策略等工具函数
├── docs/                          # 完整文档，涵盖部署、API、运维与开发
├── scripts/                       # 辅助脚本：批量导入、导出、数据清理
├── tests/                         # 单元测试与集成测试（Jest + Supertest）
├── .env.example                   # 环境变量模板
├── docker-compose.yml             # 本地开发用的 PostgreSQL + Redis 组合
├── Dockerfile                     # 多阶段生产镜像构建文件
└── package.json                   # 根包管理，包含 pnpm workspace 配置
```

## 贡献指南

1. 阅读 `docs/development.md` 了解项目架构、技术栈选型（Next.js + Prisma + Tailwind）及代码风格规范，确保提交的代码通过 ESLint 与 Prettier 检查。

2. 在 Issue 列表中选择未被认领的任务，或提交新的 Issue 描述你发现的问题或建议的新功能。重大变更请先通过 Issue 与维护者沟通设计思路，避免无效开发。

3. Fork 本仓库并创建功能分支，分支命名采用 `feature/xxx` 或 `fix/xxx` 格式。提交信息遵循 Conventional Commits 规范（如 `feat: add batch import progress bar`）。

4. 编写或更新对应的单元测试与集成测试，确保新代码覆盖率不低于 80%。涉及数据库 Schema 变更时，需同时提供迁移脚本与回滚方案。

5. 提交 Pull Request 前运行 `pnpm run validate` 以执行全量检查（含类型检查、测试、构建）。PR 描述中需清晰说明改动内容、测试方式及影响范围，至少一名项目维护者审核通过后方可合并。

## 常见问题

**Q：健康检查会频繁请求外部站点，是否会对目标服务器造成压力？**

A：健康检查默认间隔为 24 小时，且采用顺序执行而非并发请求，每次检查最多不超过 5 个并发连接。对于每个目标域名，我们会读取 robots.txt 并遵循 Crawl-delay 指令。您可以通过 `HEALTH_CHECK_INTERVAL` 和 `HEALTH_CHECK_CONCURRENCY` 环境变量调整策略。此外，缓存机制会减少对同一链接的重复访问。

**Q：导入大量浏览器书签时，页面元数据抓取速度较慢，如何优化？**

A：元数据抓取在导入过程中是异步队列执行的，默认并发数为 3，不会阻塞前端响应。您可以在 `worker/src/fetcher/queue.ts` 中调整 `MAX_CONCURRENT_FETCHES` 参数。对于大型导入（超过 500 条），建议使用 CLI 脚本 `pnpm run import:bulk --file=bookmarks.html` 在后台运行，完成后会通过日志输出统计结果。

**Q：如何升级到包含新功能的主版本，迁移是否复杂？**

A：每个主版本发布时，我们会在 `docs/migration-guide.md` 中提供详细的升级步骤，包括数据库迁移命令、环境变量变更说明以及弃用 API 的过渡期安排。通常您只需执行 `pnpm run db:migrate` 并更新 `.env` 中的新增配置项即可。所有迁移均为向前兼容，旧版本数据无需手动转换。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-07-06 00:36:02
