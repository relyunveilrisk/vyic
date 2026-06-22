# Meijia World Bridge

Meijia World Bridge is a comprehensive technical resource aggregation and external link management platform designed for developers, researchers, and technical content curators. The project addresses the growing need for structured, maintainable, and version-controlled collections of external technical references, domain resources, and event-related URLs that often lack proper organization in personal bookmark systems or scattered documentation files.

Targeting technical leads, documentation engineers, and open-source maintainers, Meijia World Bridge provides a standardized approach to managing large volumes of external links with contextual metadata, categorization schemas, and automated validation pipelines. The platform treats link collections as code, enabling pull request workflows, automated dead-link detection, and dependency graph analysis for interconnected web resources.

## 功能概览

- **Hierarchical Link Classification** - Organize external URLs into multi-level taxonomies with support for tags, priority scoring, and expiration date tracking.
- **Automated Reachability Testing** - Scheduled background jobs that ping each registered URL to detect downtime, redirect chains, or TLS certificate expiry.
- **Markdown-Based Data Store** - All link metadata stored as human-editable Markdown files with YAML frontmatter, enabling version control and offline editing.
- **Dependency Mapping** - Visualize relationships between linked resources (e.g., CDN dependencies, API endpoint consumers, referrer chains).
- **Custom Field Templates** - Define per-category schemas for additional fields such as region restrictions, language availability, and maintenance contacts.
- **Batch Import/Export** - CSV, JSON, and OPML import/export for migration from bookmark managers or legacy documentation systems.
- **Access Control Policies** - Role-based view restrictions for private internal links versus public-facing resources, with audit logging.
- **Webhook Notifications** - Trigger Slack, email, or custom HTTP callbacks when monitored URLs change status or approach expiration dates.

## 应用场景

- **Technical Documentation Portals** - Documentation teams maintain thousands of cross-references to external specifications, SDK downloads, and community forums. Meijia World Bridge provides a single source of truth for all such links, with automated validation preventing broken references in production docs.
- **Open-Source Project Asset Management** - Projects with multiple mirrors, distribution channels, or regional endpoints can centralize their resource lists. Maintainers review link updates via pull requests, ensuring all releases point to correct and accessible artifacts.
- **Event-Driven Resource Coordination** - For large-scale online events with dozens of sub-domains, registration pages, and live-streaming endpoints, the platform tracks every URL's availability and redirect behavior, generating real-time status dashboards for operations teams.
- **Research Reference Indexing** - Academic and industry research groups aggregate hundreds of dataset URLs, tool repositories, and benchmark websites. The system tags each link by research domain, publication year, and access restrictions, facilitating reproducible experimental setups.
- **Compliance and Audit Trail** - Regulated environments require proving that all external dependencies are accessible and meet security standards. Meijia World Bridge logs every validation attempt and changeset, producing compliance-ready reports.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/meijia-world/meijia-world-bridge.git
cd meijia-world-bridge

# Install dependencies using Poetry
poetry install --no-dev

# Copy environment template and configure your database
cp .env.example .env
python scripts/init_db.py

# Run the development server
poetry run gunicorn --config gunicorn-dev.py app:application
```

After startup, visit the local instance at http://localhost:8080 and complete the initial admin account setup via the CLI tool:
```bash
poetry run flask create-admin --email admin@example.com
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.10 - 3.12 | 核心运行时，使用 typing 及 async 特性 |
| PostgreSQL | 14.0+ | 主数据存储，包含 JSONB 字段用于元数据 |
| Redis | 7.0+ | 缓存层与分布式锁，用于定时任务协调 |
| Node.js | 20.x LTS | 仅用于前端构建工具（Vite） |
| RabbitMQ | 3.12+ | 消息队列，处理异步验证任务 |
| Nginx | 1.24+ | 生产环境反向代理与静态文件服务 |
| Poetry | 1.7+ | Python 依赖管理与打包工具 |
| Docker | 24.0+ | 可选容器化部署方案 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | /docs/user-guide/ | 如何添加链接、分类、设置验证频率以及查看状态仪表板 |
| 管理员指南 | /docs/admin/ | 如何进行系统配置、用户管理、审计日志导出及性能调优 |
| API 参考 | /docs/api/ | 所有 RESTful 端点的请求/响应格式、认证方式及分页参数 |
| 开发者文档 | /docs/developer/ | 如何扩展验证器、编写自定义钩子、贡献核心代码及测试规范 |
| 运维手册 | /docs/ops/ | 部署拓扑、监控指标解读、备份恢复策略及故障排查流程 |
| 设计决策 | /docs/design/ | 为什么选择特定数据模型、任务队列架构及一致性权衡说明 |

## 资源列表

### 核心活动域名

meijiamoshijiebei2026.org

meijiamoshijiebeifenzu.org

meijiamoshijiebeisaicheng.org

meijiamoshijiebeishijian.org

meijiamoshijiebeizhuanbo.org

mjmshijiebeisaicheng.org

mjmshijiebeizhuanbo.org

## 项目结构

```
meijia-world-bridge/
├── app/                                # 主应用程序包
│   ├── api/                            # RESTful 端点 (v1, v2 版本)
│   │   ├── routes/                     # 路由定义：links, checks, users, groups
│   │   └── schemas/                    # Pydantic 请求/响应模型
│   ├── core/                           # 核心业务逻辑
│   │   ├── link_manager.py             # 链接增删改查、分类树维护
│   │   ├── validator_engine.py         # 异步验证调度器与结果聚合
│   │   └── dependency_graph.py         # 链接关系图谱构建与循环检测
│   ├── models/                         # SQLAlchemy ORM 实体
│   │   ├── link.py                     # 链接实体含 url, status, metadata
│   │   ├── check_history.py            # 每次验证记录与响应摘要
│   │   └── user.py                     # 用户账号、角色、偏好设置
│   ├── services/                       # 外部服务集成
│   │   ├── notifier.py                 # 邮件/Slack/Webhook 发送
│   │   ├── redis_client.py             # 缓存与任务锁封装
│   │   └── rabbitmq_publisher.py       # 任务发布与消费回调
│   ├── tasks/                          # Celery 定时与异步任务
│   │   ├── scheduled_checks.py         # 每 6 小时全量扫描任务
│   │   └── cleanup.py                  # 历史记录归档与过期清理
│   └── utils/                          # 工具函数
│       ├── url_normalizer.py           # 协议补全、路径清理、查询排序
│       └── markdown_parser.py          # 读取/写入 Markdown 元数据块
├── config/                             # 环境配置 (development, staging, production)
│   ├── settings.py                     # 基础配置类
│   └── logging.yaml                    # 结构化日志格式
├── frontend/                           # Vue 3 + Vite 管理界面
│   ├── src/                            # 组件、store、路由
│   └── dist/                           # 生产构建输出（部署时生成）
├── scripts/                            # 运维与开发辅助脚本
│   ├── migrate_db.py                   # Alembic 迁移运行器
│   ├── seed_demo_data.py               # 填充示例链接与分类
│   └── validate_all_links.py           # 命令行强制立即验证所有 URL
├── tests/                              # 单元测试与集成测试
│   ├── unit/                           # 针对核心模块的快速测试
│   └── integration/                    # 需要数据库/Redis 的测试
├── docker-compose.yml                  # 开发环境全栈编排 (app + db + redis + rabbitmq)
├── Dockerfile                          # 多阶段构建镜像
├── pyproject.toml                      # Poetry 依赖与项目元数据
├── alembic.ini                         # 数据库迁移配置
└── README.md                           # 本文档
```

## 贡献指南

1. 阅读设计决策文档 (/docs/design/) 了解系统架构与权衡，确保您的提议与项目愿景一致。对于新功能或重大改动，建议先创建一个 Issue 进行讨论，避免不必要的实现工作。

2. 本地开发环境准备：克隆仓库后运行 `docker-compose up -d` 启动所有服务，再执行 `poetry install --with dev` 安装开发依赖。运行 `pre-commit install` 启用代码风格与 Lint 预检查钩子。

3. 代码提交规范：遵循 Conventional Commits 格式（feat:, fix:, docs:, refactor:, test:）。每个提交应保持原子性，相关变更分组提交。提交前务必通过 `poetry run pytest` 全部测试用例，并确保覆盖率不低于 85%。

4. 新增验证器或扩展功能：在 /app/core/validators/ 下创建新模块，继承 BaseValidator 类并实现 check() 方法。随后在 /app/core/validator_registry.py 中注册，并补充对应的单元测试与集成测试。

5. 文档更新：任何 API 变更、配置项新增或行为调整都必须同步更新 /docs/ 下对应章节。用户手册需要提供清晰的示例，运维手册需注明对部署产生的影响。

## 常见问题

**Q: 系统如何处理需要登录或带有动态 Session 的 URL 验证？**

A: 默认验证器仅检查 HTTP 状态码和响应时间，不处理交互式登录。对于需要认证的资源，管理员可在链接元数据中标记 "auth_required" 标签，系统会跳过自动验证并显示提示。也可以编写自定义验证器子类，使用凭据库或 OAuth 令牌进行模拟登录验证，具体参考开发者文档中 "扩展验证器" 章节。

**Q: 如果监控的域名迁移或变更了 TLS 证书，系统能否自动适配？**

A: 验证引擎会自动跟随 301/302 重定向最多 5 次，并记录最终目标。对于 TLS 证书问题，系统会记录证书链、过期时间和主机名匹配状态，但不会自动信任自签名或过期证书。管理员可以通过管理界面标记 "tls_override" 字段来忽略特定证书错误，但生产环境建议保持严格模式以发现安全风险。

**Q: 链接数量达到万级以上时，定时验证任务会不会造成系统负载过高？**

A: 系统采用 Redis 分布式锁加 RabbitMQ 任务队列实现分片处理。默认配置下，每个工作节点每小时处理 5000 个链接的验证任务，间隔时间为 6 小时全量扫描。对于更大规模部署，运维人员可以在配置中调整 worker_concurrency 和 batch_size 参数，并通过 /docs/ops/scaling.md 指南进行水平扩展。验证结果会经过压缩存储，历史记录自动归档到单独的时序表。

## 许可证

MIT License

Copyright (c) 2026 Meijia World Bridge Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 7 | 生成时间: 2026-06-22 23:48:58
