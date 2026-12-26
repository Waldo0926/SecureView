# SecureView

[English](README.md) · **中文**

> 一个安全文件加密与共享平台，由 Monash University Malaysia **FIT3161/FIT3162 MCS21** 四人毕业设计团队开发。

[![在线站点](https://img.shields.io/badge/在线站点-secureview.tech-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://secureview.tech)
[![API 文档](https://img.shields.io/badge/API-Swagger_UI-85ea2d?style=for-the-badge&logo=swagger&logoColor=black)](https://secureview.tech/docs)
[![状态](https://img.shields.io/badge/状态-已上线运行-16a34a?style=for-the-badge)](#功能)
[![在线率](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FWaldo0926%2Fuptime%2FHEAD%2Fapi%2Fsecureview%2Fuptime.json&style=for-the-badge)](https://waldo0926.github.io/uptime/history/secureview)
[![源码](https://img.shields.io/badge/源码-仅供查看-475569?style=for-the-badge)](#关于这份副本)
[![许可证](https://img.shields.io/badge/许可证-保留所有权利-dc2626?style=for-the-badge)](LICENSE)

![Vue 3](https://img.shields.io/badge/Vue_3-TypeScript-42b883?logo=vuedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479a1?logo=mysql&logoColor=white)
[![Tests](https://github.com/Waldo0926/SecureView/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Waldo0926/SecureView/actions/workflows/tests.yml)

**2026年12月6日与团队仓库同步（团队提交 `48dd36f`）。**

## 项目概览

SecureView 在**浏览器内、上传之前**完成文件加密。服务器只保存密文和被包裹的密钥材料，授权用户可以共享、撤销、下载文件并查看访问记录。

服务器保存公钥、加密后的私钥包、密文和被包裹的文件密钥。用户的加密口令、明文私钥、明文文件密钥和明文文件不会出现在API请求或数据库记录里。

SecureView 已经在 **[https://secureview.tech](https://secureview.tech)** 正式运行（请输入完整的 https:// 地址）。这个仓库包含项目的源码、测试和文档，从团队仓库复制过来，去掉了测试账号和服务器细节，另外有这份产品和我个人贡献的介绍。代码只供阅读，不是开源项目（见 [LICENSE](LICENSE)）。

### 一览

| | |
|---|---|
| **项目** | 文件在浏览器内加密后再存储和共享的Web应用 |
| **团队** | 四人毕业设计（FIT3161/FIT3162，MCS21组） |
| **我的部分** | 团队合并的220个PR中190个由我提交：测试与CI、安全功能、部署与运维 |
| **技术栈** | Vue 3 + TypeScript、FastAPI、MySQL 8.4、Nginx、Docker、GitHub Actions |
| **测试** | 725个后端单元测试，连接MySQL的793个测试覆盖率87%，901个前端测试，977个前端线上测试（10月13日预发布运行），57个浏览器测试 |
| **压测** | 22,264次操作，0次完整性失败；修复100用户并发问题，上传失败率从最高78%降到0% |

## 我的贡献

截至 **2026年12月14日**，项目共合并220个PR，其中 **190个由我提交**；我共提交 **198个PR**，并创建 **29个issue**。10月6日以后合并的PR除了9个Dependabot依赖更新，其余都是我提交的。

### 测试与质量工程

- 编写负载/容量测试工具并完成预发布容量测试。
- 定位并修复100用户数据库连接池故障，以及两个MySQL并发死锁，并补充回归测试。
- 建立CI质量闸门、MySQL 8.4发布闸门、线上端到端测试、并发/故障注入覆盖和Playwright浏览器测试。
- 搭建隔离环境和线上环境的密文篡改测试。
- 增加手机宽度浏览器检查、布局审计，以及后续全站文字审计。
- 运行OWASP ZAP、pip-audit、npm audit并修复安全响应头问题。

### 安全与产品功能

- 新增AES-256-GCM-SIV和XChaCha20-Poly1305，使文件加密方案扩展到六种。
- 开发Security Agent及后续证据/事件去重能力。
- 搭建完整性与恢复链路、每日检查和单文件恢复视图。
- 实现上传滥用限制、高风险文件提醒和接收者密钥指纹确认。
- 加入修改加密口令和口令强度检查，让AES-192-GCM在所有浏览器可用，并在服务器端也校验加密测试向量。
- 加固账户：注册时不再暴露邮箱是否已存在，删除账户有频率限制，管理员重置后服务器强制改密码，最后一个管理员账户受保护。
- 审计日志加入按事件类型、结果、日期和关键词筛选并分页加载；每次下载和共享都重新输入口令。
- 开发Help Assistant、中英文界面、管理员控制台、账户详情/登录密码重置、文件详情、密文预览和可视化加密步骤。
- 实现早期核心浏览器流程，包括下载解密、接收者密钥重新包裹、私钥文件解锁、空闲锁定、会话续期和账户删除。

### 部署、运维与文档

- 搭建并维护只部署CI通过提交的受保护自动部署。每次部署后核对线上后端报告的commit是不是刚部署的那个，不对就回滚。
- 部署和加固Nginx/HTTPS、安全响应头、限流和fail2ban。
- 加入加密异地备份、干净主机恢复验证、数据一致性检查、监控和脱敏运维证据。
- 维护中英双语架构、安全、威胁模型、测试、性能和发布文档，以及期末展示证据。

## 功能

- **六种浏览器端AEAD算法**：AES-128-GCM、AES-192-GCM、AES-256-GCM、AES-256-GCM-SIV、ChaCha20-Poly1305和XChaCha20-Poly1305，默认AES-256-GCM。
- **RSA-OAEP密钥包裹**：浏览器把文件DEK重新包裹给每个授权接收者的公钥。
- **受控共享与撤销**：按精确用户名或邮箱共享，共享前确认接收者密钥指纹，并可撤销之后经服务器的访问。
- **文件详情与加密证据**：显示明文/密文精确大小、密文SHA-256、访问者、操作记录，支持下载密文、密文预览和真实加密步骤耗时。
- **完整性保护**：下载前SHA-256校验、AEAD认证标签校验、每日完整性巡检和管理员Integrity视图。
- **防篡改审计记录**：安全敏感事件采用哈希链，管理员可以验证整条链，日志可以按事件类型、结果、日期和关键词筛选。
- **基于角色的管理**：USER、ADMIN和RECOVERY_OFFICER三种角色，并带有受管控的恢复流程。
- **Security Agent**：只读、基于规则的管理视图，把安全发现按优先级排好，并附上证据和建议操作。
- **口令安全**：用户可以修改加密口令，太弱或和账户信息相关的口令会被拒绝，每次下载和共享都要重新输入口令。
- **账户管理**：管理员可以查看账户元数据，并把用户的**登录密码**重置为一次性临时密码，用户之后在Settings里改成自己的密码。加密口令只在客户端，管理员看不到。
- **Help Assistant**：在浏览器本地根据项目内容回答使用和产品问题，不用大模型，也不会把问题发到别的服务。
- **中英双语**：公开页面和登录后的工作区都能切换English / 简体中文。
- **新版界面**：“Sealed”设计，包括登录后侧边栏、居中页面标题、上传Seal Receipt、响应式My Files详情侧栏、手机布局和重新设计的公开页面。

## 图文流程

2026年10月界面改版后拍摄，使用虚构的示例数据。

| 1. 选择文件 | 2. 浏览器内加密 |
|---|---|
| ![选择文件](https://secureview.tech/walkthrough/01-select-zh.webp) | ![浏览器内加密](https://secureview.tech/walkthrough/02-encrypt-zh.webp) |

| 3. 管理加密文件 | 4. 分享给已确认的接收者 |
|---|---|
| ![管理加密文件](https://secureview.tech/walkthrough/03-file-zh.webp) | ![分享给已确认的接收者](https://secureview.tech/walkthrough/04-recipient-zh.webp) |

| 5. 接收者本地解锁 | 6. 验证并下载 |
|---|---|
| ![接收者本地解锁](https://secureview.tech/walkthrough/05-unlock-zh.webp) | ![验证并下载](https://secureview.tech/walkthrough/06-download-zh.webp) |

### 操作视频

Help页面用了3段在新版界面上录制的1080p视频：

- **[SecureView工作流程](https://secureview.tech/videos/how-it-works.mp4)**：整体流程与信任边界。
- **[加密并上传](https://secureview.tech/videos/encrypt-upload.mp4)**：本地加密、封存和上传。
- **[共享并打开](https://secureview.tech/videos/share-open.mp4)**：确认接收者、共享与本地解锁。

视频封面和英文图文流程见 **[docs/MEDIA.md](docs/MEDIA.md)**。

## 架构

~~~mermaid
flowchart LR
U[用户浏览器<br/>WebCrypto + AEAD] -->|HTTPS| N[Nginx]
N --> F[Vue 3 + TypeScript SPA]
N -->|/api/v1| A[FastAPI]
A --> D[(MySQL 8.4)]
A --> S[(加密对象存储)]
A --> L[审计链、RBAC、完整性与Security Agent]
classDef client fill:#dbeafe,stroke:#2563eb,color:#0f172a
classDef server fill:#ede9fe,stroke:#7c3aed,color:#0f172a
classDef data fill:#dcfce7,stroke:#16a34a,color:#0f172a
class U,F client
class N,A,L server
class D,S data
~~~

Vue前端负责文件加密和账户密钥。FastAPI后端负责认证授权、请求校验、业务事务、追加审计记录，以及保存密文和元数据，从不解密用户文件。

| 领域 | 技术 |
|---|---|
| 前端 | Vue 3、TypeScript、Vite、WebCrypto |
| 后端 | FastAPI、Python、Pydantic、SQLAlchemy、Alembic |
| 数据库 | MySQL 8.4 |
| 密码学 | AES-GCM、AES-GCM-SIV、(X)ChaCha20-Poly1305、RSA-OAEP、Argon2id、SHA-256 |
| 测试 | pytest、Vitest、Playwright、自研压测工具、OWASP ZAP、pip-audit、npm audit |
| 基础设施 | Linux、Nginx、Docker、systemd、GitHub Actions自托管runner |

## 安全设计

- 每个文件在浏览器中生成独立的DEK。
- 认证加密同时保护文件机密性和完整性。
- RSA-OAEP（SHA-256）分别为所有者和每个授权接收者包裹文件密钥。
- 登录密码在服务器端用Argon2id哈希。
- 独立的加密口令只在浏览器中用于派生密钥加密材料，不发送到服务器。
- 忘记加密口令时，可以用自己保存的私钥文件恢复访问。
- 审计记录使用哈希链，事后修改历史能被发现。
- 存储配额、磁盘空间保护和限流用来减少上传滥用。
- 服务器只有密文，没法对共享文件做恶意软件扫描，所以接收可执行文件或可含宏文件时会提示风险。

SecureView 是已经上线运行的**大学团队项目**，安全性**没有经过独立审计**。公开版安全模型和已知局限见 **[docs/SECURITY_OVERVIEW.md](docs/SECURITY_OVERVIEW.md)**。

## 测试与验证

### 自动化测试

`main` 分支最新 GitHub Actions CI（2026 年 12 月）与 2026 年 10 月 13 日预发布环境全量运行结果：

- **725个后端单元测试**通过（覆盖率82%）。
- 连接真实MySQL 8.4的完整后端套件共 **793个测试**，0个跳过，覆盖率 **87%**。
- **901个前端测试**通过（语句覆盖率77.4%），连接真实后端的前端线上套件共 **977个测试**，0个跳过（10月13日预发布运行）。
- **57个Playwright浏览器测试**（10月13日预发布运行）。
- 线上端到端测试覆盖：邮件验证码注册、会话续期与重放拒绝、账户解锁、六种算法、上传/下载、共享/撤销、审计可见性、越权拒绝和账户删除。
- Playwright通过真实浏览器跑注册、上传、解锁、下载、逐字节比对、共享、撤销和退出。
- 并发测试覆盖会话上限、审计哈希链、密钥重新包裹、重复共享和恢复竞态。
- 故障注入覆盖数据库提交失败、对象存储失败、损坏信封和伪造签名。
- 密码学向量与OpenSSL、libsodium和RFC 8452参考结果比对。

### 容量与性能

2026年10月3日和4日的预发布环境测试记录：

- **22,264次操作**。
- **5,094次下载验证**，**0次完整性失败**。
- 常见文件类型从1MB到 **500MB** 都逐字节往返一致。
- 实测 **50个并发用户**以内无服务器错误。
- 100用户测试暴露出数据库连接池和线程池互相等待：CPU平均只有3%，却有65%到78%的上传返回HTTP 500。
- 修复后，100用户上传失败率降到 **0%**，吞吐从 **0.33次/秒提升到56次/秒**，预发布复测 **102/102次上传**成功。

2026年10月9日通过公网地址又跑了一次：**18,256次操作**、**7,444次下载验证**，**0次完整性失败**，100用户时没有HTTP 500。部分上传收到HTTP 429，因为整个测试来自同一个地址，触发了单地址限流。

### 安全检查

- OWASP ZAP基线扫描：**0 FAIL**。在Nginx补上静态资源安全响应头后，结果是 **0 FAIL、5 WARN、62 PASS**，2026年10月12日复扫结果相同。
- pip-audit和npm audit：记录时生产依赖没有发现问题。
- 篡改演练直接修改存储的密文，确认下载被拒绝；就算同时改掉记录的SHA-256，AEAD认证也会拒绝。
- 加密异地备份用干净主机恢复演练验证。

更多内容见 **[docs/TESTING_AND_PERFORMANCE.md](docs/TESTING_AND_PERFORMANCE.md)**。

## 仓库结构

| 目录 | 内容 |
|---|---|
| [frontend/](frontend/) | Vue 3 + TypeScript应用、浏览器端加密、单元测试和Playwright浏览器测试 |
| [backend/](backend/) | FastAPI应用、Alembic迁移、运维脚本和pytest测试 |
| [database/](database/) | MySQL初始化、表结构和校验SQL |
| [deployment/server/](deployment/server/) | Nginx配置、systemd单元、部署、备份和告警脚本 |
| [loadtest/](loadtest/) | 容量测试用的压测工具 |
| [security-lab/](security-lab/) | 隔离环境里的密文篡改演练 |
| [.github/workflows/](.github/workflows/) | 本仓库每次推送都会跑的测试：后端单元测试、前端测试、MySQL发布门禁 |
| [ci/](ci/) | 团队完整的GitHub Actions工作流，仅作参考 |
| [docs/](docs/README.md) | 设计、安全、测试和运维文档，测试报告和扫描结果 |
| [changelog/](changelog/CHANGELOG.md) | 完整的工程变更记录 |

团队本地运行的方法见 **[docs/DEVELOPER_GUIDE.zh-CN.md](docs/DEVELOPER_GUIDE.zh-CN.md)**。

## 文档

- **[docs/README.md](docs/README.md)**：全部文档索引。
- **[CHANGELOG.md](CHANGELOG.md)**：简短的公开里程碑记录。
- **[docs/MEDIA.md](docs/MEDIA.md)**：中英文截图和视频。
- **[docs/SECURITY_OVERVIEW.md](docs/SECURITY_OVERVIEW.md)**：公开安全模型与局限。
- **[docs/TESTING_AND_PERFORMANCE.md](docs/TESTING_AND_PERFORMANCE.md)**：测试策略与性能数据。

## 关于这份副本

这是四人团队仓库的一份副本，最早作为一个提交发布，之后会不定期从团队仓库同步。提交历史和PR留在团队仓库里，所以这里的git blame看不出每个文件是谁写的。我做的部分见[我的贡献](#我的贡献)。

发布前去掉了：测试账号密码、CI runner的主机配置、服务器公网IP、备份桶名、内部Docker网关地址和服务器的sshd规则。

后端单元测试、前端测试和MySQL 8.4发布门禁在本仓库也会跑，用的是GitHub托管的runner（`.github/workflows/tests.yml`），所以顶部的徽章反映的是这份代码本身。线上端到端测试和篡改演练需要已去掉的测试账号，这里不跑。

代码公开是为了让人看，不是开源项目：复制、修改、部署或再使用都需要书面许可，见 [LICENSE](LICENSE)。

---

**项目：** SecureView · **学校：** Monash University Malaysia · **课程：** FIT3161 / FIT3162 · **团队：** MCS21 · **团队人数：** 四人

**我的另一个线上项目：** [Monash Hub](https://github.com/Waldo0926/monash-hub)，地址 [monashhub.secureview.tech](https://monashhub.secureview.tech)，是我个人做的项目，放在子域名上，不属于 SecureView 团队的工作。
