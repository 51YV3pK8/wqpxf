# Resource Atlas

Resource Atlas 是一个面向技术研究者、运维工程师与信息聚合者的外链资源编目与合规性巡检工具。该项目不直接托管任何第三方内容，而是提供结构化的资源索引、可用性监控与元数据标注能力，帮助用户系统化管理和发现分散在多个独立站点中的有价值信息。Resource Atlas 适用于需要批量跟踪行业门户、组织官网、技术博客或商业站点更新状态与内容变更的场景，通过轻量级脚本实现资源的可观测性。

## 功能概览

- **资源编目引擎**：基于 YAML 配置的多源外链导入与分类管理，支持正则表达式过滤和标签系统。
- **可用性探针集**：周期性发起 HTTP/HTTPS 请求，检测目标站点的响应码、响应时间与 TLS 证书有效期。
- **变更差异追踪**：对指定资源路径（如 `/sitemap.xml` 或 `/robots.txt`）进行内容哈希比对，记录变更时间线。
- **结构化报告输出**：生成 Markdown 或 JSON 格式的巡检报告，便于集成到 CI/CD 或监控告警管道。
- **元数据手工标注接口**：允许用户为每个资源添加备注、分类（如“健康资讯”、“电子元器件”、“企业官网”）与维护责任人。

## 应用场景

1. **企业法务与合规部门**：定期巡检合作伙伴或供应商官网（如 juerkang.com）的备案信息、版权声明与联系方式是否变更，确保对外链接的合法性与有效性。
2. **行业信息聚合站维护者**：对 xintedianzi.com 等电子技术类站点进行内容变更监控，当产品目录或技术文档更新时触发通知，便于快速同步至自建平台。
3. **区域产业资源整理**：跟踪 dunhe.org、qhdsme.com 等组织或中小企业服务站的公告、活动或政策页面，自动生成周报供内部决策参考。
4. **独立运维人员**：对多个非标准化站点（如 028yanghetang.com）进行健康检查与证书过期预警，避免因第三方站点宕机导致自身系统的外链故障。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/resource-atlas/resource-atlas.git
cd resource-atlas

# 安装依赖（使用 pip 与虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 运行完整资源巡检（默认配置文件为 config/resources.yaml）
python atlas.py --check-all --report-format markdown --output-dir ./reports
```

## 安装要求

| 依赖组件            | 必需性 | 说明                                                                 |
|---------------------|--------|----------------------------------------------------------------------|
| Python 3.9+         | 必需   | 核心运行环境，低于此版本不支持 asyncio 与类型注解新特性。            |
| requests 2.31.0     | 必需   | 用于发起同步 HTTP 请求，处理重定向与自定义头部。                     |
| PyYAML 6.0.1        | 必需   | 解析资源列表、分类规则与巡检周期的 YAML 配置文件。                   |
| cryptography 41.0.7 | 可选   | 若启用 TLS 证书有效期检查（–check-cert），则必须安装。               |
| lxml 4.9.3          | 可选   | 用于解析 HTML 中的 `<a>` 标签并提取外链资源，非核心但强烈推荐。       |
| pytest 7.4.0        | 开发用 | 运行单元测试与集成测试套件，不影响生产环境运行。                     |

## 文档导航

| 层面         | 目录                        | 回答的问题                                                              |
|--------------|-----------------------------|-------------------------------------------------------------------------|
| 用户手册     | `docs/user/quickstart.md`   | 如何配置我的第一个资源列表？如何定义巡检周期与告警阈值？                |
| 运维指南     | `docs/ops/monitoring-guide.md` | 如何将巡检报告接入 Prometheus + Alertmanager？如何处理批量资源超时？  |
| 开发者文档   | `docs/dev/api-reference.md` | `atlas.py` 中的核心类 `ResourceRegistry` 与 `ProbeEngine` 的方法签名。 |
| 配置示例库   | `examples/`                 | 针对不同场景（政府站点、电商、技术博客）的 `resources.yaml` 完整示例。   |

## 资源列表

### 健康与中医类资源
- [https://www.juerkang.com](https://www.juerkang.com)

### 电子与元器件类资源
- [https://www.xintedianzi.com](https://www.xintedianzi.com)

### 社区与公益组织类资源
- [https://www.dunhe.org](https://www.dunhe.org)

### 区域经济与中小企业服务类资源
- [https://www.qhdsme.com](https://www.qhdsme.com)

### 中医诊疗与养生类资源
- [https://www.028yanghetang.com](https://www.028yanghetang.com)

## 项目结构

```
resource-atlas/
├── atlas.py                  # 主入口脚本：参数解析、任务编排
├── requirements.txt          # pip 依赖列表（含 requests, pyyaml）
├── config/
│   ├── resources.yaml        # 核心配置：目标URL、分类、巡检间隔
│   └── probes.yaml           # 探针行为：超时阈值、重试次数、User-Agent
├── core/
│   ├── __init__.py
│   ├── registry.py           # ResourceRegistry类：加载YAML、索引构建
│   ├── probe.py              # ProbeEngine类：执行HTTP/HTTPS探测
│   └── diff.py               # 变更检测：内容哈希、响应体对比
├── reporters/
│   ├── markdown_reporter.py  # 生成可读性强的Markdown报表
│   └── json_reporter.py      # 输出结构化JSON供下游消费
├── utils/
│   ├── cert_checker.py       # TLS证书有效期提取（依赖cryptography）
│   └── logger.py             # 统一日志格式与滚动文件管理
├── tests/
│   ├── test_registry.py      # 资源编目单元测试
│   └── test_probe.py         # 探针模拟与网络异常测试
└── reports/                  # 默认输出目录（gitignore，运行时创建）
```

## 贡献指南

1. **提交问题报告**：请在 GitHub Issues 中使用提供的 `bug_report.md` 模板，附上配置文件片段、运行命令与完整错误堆栈。
2. **新增资源分类**：通过 Pull Request 更新 `config/schemas/category_schema.json`，并在 `examples/` 中添加相应 YAML 示例。
3. **编写探针插件**：继承 `core/probe.py` 中的 `BaseProbe` 抽象类，实现 `run()` 方法，并在 `ProbeEngine` 中注册。
4. **完善文档**：针对 `docs/` 下的任意 `.md` 文件进行修正或补充，尤其是针对非技术人员的使用说明。
5. **本地测试要求**：所有 PR 必须通过 `pytest tests/` 且覆盖率不低于 80%，同时使用 `black` 与 `isort` 格式化代码。

## 常见问题

**问：目标站点屏蔽了默认 User-Agent 或反爬虫规则，如何应对？**  
答：编辑 `config/probes.yaml` 中的 `custom_headers` 字段，可设置 `User-Agent: Mozilla/5.0 (compatible; ResourceAtlas/1.0)` 或更接近真实浏览器的字符串。同时支持配置 `delay_between_requests` 以降低请求频率，避免触发限流。

**问：巡检报告显示某个资源返回 200 OK，但我手动打开浏览器时站点明显异常（例如显示数据库连接错误），为什么？**  
答：默认探针仅检查 HTTP 状态码与基础响应体长度。若需内容级别的有效性判断，请启用 `config/resources.yaml` 中对应条目的 `content_keywords` 选项（例如 `["正常","在线"]`），并设置 `keyword_match_ratio: 0.7`。探针会在响应中搜索这些关键词，若匹配度低于阈值则标记为“内容异常”。

**问：能否同时监控站点的 www 子域与裸域（非 www）？**  
答：可以。在 `resources.yaml` 中将两个 URL 作为独立条目添加，并通过 `tags` 字段（如 `- "duplicate-check"`）标记。程序会各自独立探测，并在报告中显示响应差异。建议启用 `follow_redirects: true` 以自动规范化最终地址。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 18:54:35
