<p align="center">
  <img src="assets/banner.png" alt="media-subtitle-audit banner" width="100%" />
</p>

<h1 align="center">media-subtitle-audit</h1>

<p align="center">
  <strong>个人影视与参考影片库规格体检、分语种字幕补齐及标签资产管家</strong><br />
  面向绿联 AI NAS（UGOS / Uliya）的纯声明式编排型 Skill
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT" />
  <img src="https://img.shields.io/badge/Uliya_Skill_Kit-v2.2.0-0ea5e9.svg" alt="Uliya Skill Kit v2.2.0" />
  <img src="https://img.shields.io/badge/Static_Check-PASS_(0_err_%2F_0_warn)-22c55e.svg" alt="Static Check Pass" />
  <img src="https://img.shields.io/badge/External_Scripts-None_(Pure_Markdown)-64748b.svg" alt="Pure Markdown" />
</p>

> 绿联首届 AI NAS 黑客松｜Skills 生态共创计划 · 赛道三（智能管理 Skills）参赛开源作品  
> 作者：**Waysyou（魏子尧 · 郑州轻工业大学）**

---

## ✨ 视觉概览

<p align="center">
  <img src="assets/poster-cover.png" alt="AI 字幕体检官封面" width="24%" />
  <img src="assets/poster-pain-points.png" alt="痛点对比" width="24%" />
  <img src="assets/poster-architecture.png" alt="三专家协同架构" width="24%" />
  <img src="assets/poster-safety.png" alt="安全护栏与审批边界" width="24%" />
</p>

---

## 一、项目简介

`media-subtitle-audit` 严格基于 **`uliya-skill-kit` v2.2.0 能力清单** 构建，串联 **`file-agent`、`media-agent`、`knowledge-agent`** 三位内置专家，将原本繁琐的片单核对、目录递归、规格体检、分语种字幕排查与 NAS 标签归档，收敛为一条**只读体检 → 分语种候选匹配 → 平台网关审批下载 → NAS 标签沉淀与报告回读**的安全闭环工作流。

### 解决的核心痛点
1. **片单与库存对不上**：一次核对最多 12 部影片的真实入库路径与缺失清单（超 12 部自动提示分批）。
2. **多语种外挂字幕排查失真**：准确区分「已有目标语种（`.zh.srt`）」「仅有非目标语种（`.en.srt`）」「未标注语言后缀（`.srt`）」与「完全缺失」，避免有英文字幕就被误跳过中文字幕检索；同时兼容 NAS 常见的 `电影名 (年份)/电影.mkv` 嵌套子目录。
3. **画质规格与大目录超时风险**：读取分辨率与音视频编码并在超 15 部时启用受控批量读取保护，防止大型目录触发超时。
4. **体检结果无法沉淀为 NAS 资产**：经审批确认后为「仍缺字幕」或「低清/老旧编码待洗版」视频绑定 NAS 标签（如 `待补字幕`、`低清待洗版`），并可导出可回读验证的 Markdown 报告。

> **适用边界**：在线字幕匹配依托公开商业影视字幕源，适用于电影、剧集与公开上映参考影片；对用户自拍原片或无正式片名的剪辑碎片，本 Skill 如实返回「无可用在线字幕」，不虚构生成或翻译。

---

## 二、技术架构与工作流

### 1. 专家与公开 CLI 能力映射（`capability-catalog.json` v2.2.0）

| 业务职责 | 负责专家 | 对应公开 CLI 能力 | 核心操作 |
| :--- | :--- | :--- | :--- |
| 有限深度目录扫描、分语种字幕核对、受控元信息与标签管理 | `file-agent` | `ug-filesystem`、`ug-filemgr` | `ls` / `find` / `mediainfo` / `tag-list` / `tag-add` / `tag-add-file` |
| 有序片单核验、在线字幕检索、网关审批下载 | `media-agent` | `ug-video` | `shortlist` / `subtitle-search` / `subtitle-download` |
| 体检、下载与标签结果报告导出与回读验证 | `knowledge-agent` | `ug-knowledge` | `save-text` |

### 2. 四步串行闭环（读写严格分离）

```mermaid
flowchart TD
    A["用户输入：目录体检 / 片单核验(≤12部) / 双入口联动 + 目标语言偏好"] --> B["Step 1 只读盘点 (file-agent / media-agent)"]
    B -->|"目录模式：有限深度递归 + 分语种字幕核对 + ≤15部 mediainfo"| C["Step 2 只读匹配 (media-agent)"]
    B -->|"片单模式：shortlist 核验库存 + 未刮削散片联动目录降级"| C
    B -.->|"空目录 / 全未入库"| S["如实停止并说明原因"]
    C -->|"仅对缺目标语种且拿到真实路径的视频调用 subtitle-search"| D["Step 3 受控变更：展示体检表 → 用户选定编号 → 网关审批 subtitle-download"]
    D --> E["Step 4 资产沉淀（按需，均需审批）"]
    E --> F["file-agent：绑定 待补字幕 / 低清待洗版 标签 (gateway 审批)"]
    E --> G["knowledge-agent：save-text 导出报告并回读 verified=true (workflow 审批)"]
```

---

## 三、仓库结构

为了严格符合官方静态检查器 `check-skill.mjs`（Skill 包根目录仅允许 `SKILL.md` 与 `references/`），本仓库将**纯净 Skill 安装包**与**文档 / 发布包 / 展示素材**做了清晰隔离：

```text
media-subtitle-audit/
├── media-subtitle-audit/                   # 纯净 Skill 上传包（已通过 static-pass：0 error / 0 warning）
│   ├── SKILL.md                            # Skill 核心入口与三专家串行编排契约
│   └── references/                         # 渐进披露参考文档
│       ├── audit-modes-and-rules.md        # 双入口联动、有限深度递归、分语种判定与批量保护
│       ├── subtitle-approval-and-report.md # 体检表规范、网关审批下载、标签沉淀与报告模板
│       └── edge-cases-and-boundaries.md    # 空目录、超 12 部拦截、未刮削散片与部分失败边界
├── dist/                                   # 打包发行与官方检查报告
│   ├── media-subtitle-audit-v1.0.0.zip     # 可直接上传/分发的纯净 Skill ZIP 包
│   ├── SHA256SUMS.txt                      # SHA-256 校验清单
│   └── static-check-report.json            # 官方 check-skill.mjs 静态检查报告
├── docs/                                   # 公开分镜脚本与测试方案（01 / 04–06 为内部提交表未纳入公开仓）
│   ├── 02-演示视频分镜与双语脚本.md
│   └── 03-实机测试方案与用例清单.md
├── assets/                                 # 仓库展示图与架构海报
├── LICENSE                                 # MIT License
└── README.md
```

> **重新打包与校验说明**：若修改了 `media-subtitle-audit/` 内文件，请在仓库根目录重新生成 `dist/media-subtitle-audit-v1.0.0.zip` 并更新 `dist/SHA256SUMS.txt`；GitHub Actions 会自动校验 ZIP 包内容与源文件及 SHA-256 清单是否一致。

---

## 四、安装与使用示例

### 运行要求
- 绿联 AI NAS（UGOS / Uliya `full main-agent` 运行时环境），开启文件管理、影视中心及知识库服务。
- **零外部依赖**：不包含任何 Python / Node.js 脚本或二进制程序，直接导入 `dist/media-subtitle-audit-v1.0.0.zip` 或 `media-subtitle-audit/` 目录即可使用。

### 常见对话示例
1. **目录体检（含嵌套目录与分语种核对）**
   > “帮我检查我的电影收藏文件夹里哪些片子缺简体中文字幕，顺便看一下分辨率和编码，先列清单不要直接下载。”
2. **片单入库核验 + 缺失补齐**
   > “帮我核对 NAS 里有没有《流浪地球》《千与千寻》《星际穿越》《不存在的电影》这几部，有的看看缺不缺中文字幕并帮我搜一下。”
3. **审批下载 + 标签沉淀 + 导出报告**
   > “先给第 1 部下载候选 1001；剩下的低清和仍缺字幕片源帮我打上对应 NAS 标签，最后导出这次结果的 Markdown 报告。”

### 常见排查
| 现象 | 原因 | 处理方式 |
| :--- | :--- | :--- |
| 刚拷入的电影提示未入库 | `shortlist` 仅查询影视中心已刮削资源 | 在影视中心触发刮削，或补充文件夹路径启用联动模式 |
| 超过 12 部片单无法一次查完 | `shortlist` 单次契约上限为 12 部 | 按提示分批（每批 ≤12 部）依次核验 |
| 超过 15 部大目录未给出全部编码 | 受控批量保护避免单文件调用超时 | 优先查看缺字幕条目规格或分批确认读取 |
| 下载字幕 / 打标停在等待审批 | 平台网关审批护栏生效中 | 在客户端审批卡片点击确认；拒绝则不修改文件 |

---

## 五、开源协议与说明

- 本项目基于 **MIT License** 开源（详见 [LICENSE](LICENSE)）。
- 能力映射、委托语法与安全合规规则依据绿联官方公开发布的 `uliya-skill-kit`（`v2.2.0` 能力清单）编写，仓库不包含任何受版权保护的影视媒体、私钥或个人数据。
