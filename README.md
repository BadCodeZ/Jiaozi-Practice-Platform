# 综合教资备考工作台

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Web%20%2F%20PWA-4285F4?logo=googlechrome&logoColor=white)](https://badcodez.github.io/Jiaozi-Practice-Platform/)
[![Release](https://img.shields.io/github/v/release/BadCodeZ/Jiaozi-Practice-Platform?label=Release)](https://github.com/BadCodeZ/Jiaozi-Practice-Platform/releases)
[![Author](https://img.shields.io/badge/Author-BadCodeZ-181717?logo=github)](https://github.com/BadCodeZ)

**Comprehensive Teacher Certification Preparation Workbench — Single-file Offline Web App**  
面向教师资格证考试（科一/科二/科三）的离线优先网页备考应用，零安装、零注册、零服务器，单文件打开即用，数据自持。

**Language**: [中文](#中文版) · [English](#english)

---

## 中文版

### 目录

- [概览](#概览)
- [相关项目](#相关项目)
- [版本对比](#版本对比)
- [版本更新说明（V1.3 → V1.8.0）](#版本更新说明v13--v180)
- [版本命名说明](#版本命名说明)
- [功能特性](#功能特性)
- [界面概览](#界面概览)
- [下载与安装](#下载与安装)
- [本地运行与质量门禁（源码）](#本地运行与质量门禁源码)
- [快速上手](#快速上手)
- [技术架构](#技术架构)
- [技术规格](#技术规格)
- [数据安全与隐私](#数据安全与隐私)
- [常见问题](#常见问题)
- [版本历史](#版本历史)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

### 概览

**综合教资备考工作台（网页端）** 是安卓端「综合教资备考平台」的网页正式版，完整覆盖核心练习闭环，并针对浏览器场景做了离线单文件、PWA 安装、键盘流与主动回忆等优化。

| 项目 | 说明 |
|------|------|
| 版本 | **V1.8.0**（对外版本号；内部 meta 2.0） |
| 主文件 | `综合教资备考工作台.html`（单文件，3.47 MB） |
| 内置题量 | 4,780 道（覆盖科一/科二全章节 + 科三 17 个学科） |
| 运行环境 | 任意现代浏览器（Chrome / Edge 推荐）；支持「添加到主屏幕」变 PWA |
| 网络依赖 | 核心功能全部离线可用，仅 AI 讲评、AI 出题与 WebDAV 同步需联网 |
| 源码 | 单文件 HTML，全部开源 |
| 作者 | BadCodeZ |

### 相关项目

- **安卓端**：`jiaozi-android` — 手机版备考应用，与网页端数据互通
  - 仓库：https://github.com/BadCodeZ/jiaozi-android
  - 安装包：https://github.com/BadCodeZ/jiaozi-android/releases

### 版本对比

| 项目 | V1.4.1 | V1.5.1 | V1.5.2 | V1.6.0 | V1.7.0 | V1.8.0（本版本） |
|------|--------|--------|--------|--------|--------|------------------|
| 主文件 | `综合教资备考工作台.html` | 同左 | 同左 | 同左 | 同左 | 同左 |
| 大小 | 3.35 MB | 3.37 MB | 3.39 MB | 3.41 MB | 3.44 MB | 3.47 MB |
| MD5 | `fc7cbf45b9c0a7130cb2a17c3eaf18a0` | `1e50bdc57d205e1f4035b62ca3c445a3` | `07cf5e433cebb71ffbb20e377c79ac66` | `869130855a42f0022fa6fd8fd3e85cbd` | `0041eb470cfb53e3242d6a49fc4f3446` | `c479a87d781fef8bf1d4ca68716f5714` |
| 主要变化 | 练习结算重构 / 遗忘曲线复习闭环 / 沉浸式练习 | 备考诊断 / 7 天路径 / 主观题采分点 / 五档条形配色修正 | 错题三跳 / 原题做对不算会 / 变式题复测 | 掌握证据链 / 考前风险清单 / 可打印掌握报告 | 数据主权 / 指纹核对 / 合并裁决 / 校订包 | 默写提取训练 / 认填默三关 / 漏点清单 |

本版本换了靶子。**卷面七成的分值在主观题上，而此前四轮一直在优化剩下三成的客观题。** 默写把主观题与知识卡的答案拆成「几条要点」，用三关逼你真把要点提出来：认（遮住回想）→ 填（挖空补词）→ 默（空白纸默写）。一条连续两次过关才升级；默不出的要点连续漏两次进「漏点清单」，考前只刷这张单子。零联网、零注册、数据仍留在本地。

---

### 版本更新说明（V1.3 → V1.8.0）

本版把重心从"记账"挪到"提分"。此前四轮（诊断路径 / 错题三跳 / 采分点 / 证据链）几乎全部落在客观题上，而教资卷面的七成分值在主观题；主观题那一边只有「给参考答案 + 自己点对错」。

- **默写（提取训练）**：主观题答案与知识卡内容本身就是几条要点并列（前者分号分句，后者顿号列举）。这套内核把它们拆成可训练的最小单元，分三关递进——**认**（遮住要点，先在脑中回想，再逐条标「想起了 / 没想起」）→ **填**（要点挖空，补回关键词）→ **默**（只给题目，空白纸上默写全部要点，按字面覆盖判定）。一条要**连续两次过关**才升级。
- **逐点记账与漏点清单**：每个要点单独记命中与漏掉次数；同一要点连续漏两次才进「漏点清单」。考前只刷这张单子，不用再从第一章重新开始。
- **只补漏的那几条**：核对完直接把缺口标出来，不用整段重写——重写全文是最容易放弃的一步。
- **知识卡共用同一套内核**：科一科二的背诵量同样按要点练，只是数据源从主观题答案换成知识卡片内容。
- **为什么不先做「更准的自动评分」**：评分发生在「已经写出来之后」，解决不了「写不出来」。而看范文只练到「认得」，练不到「想得起来」——考场上要的是后者。

---

### 同名功能在历史版本的交付

- **数据主权（V1.7.0）**：导出备份带四枚指纹（题库关键字段 / 作答记录 / 复习日期 / 校订），导入时重算对照；导入分「按文件覆盖」与「合并」两路，合并按题目 id 与最后修改时间取较新，判不出新旧的逐条摊开裁决，绝不静默覆盖；校订包可只登记或写回题库。详见下方版本历史。

---

### 版本命名说明

**网页端沿用「V1.x」对外版本号（当前 V1.8.0，内部 meta 2.0）。**

- 网页端与安卓端版本号互不对齐属正常（安卓端内部版本号为 V2.x），二者仅数据互通，不共用版本线。
- 历史文档中出现的「meta 1.0 / meta 2.0」为内部标记，对外以 V1.x 为主称呼。

---

### 功能特性

#### 练习系统

- **多种练习模式**：随机全科 / 按科目 / 章节练习 / 薄弱优先 / 仅复习错题，支持自定义题量（10/20/30/50）
- **客观题即时判**：点选选项即显示正确答案，答错后需标记错因（半强制，至少选一项），用于后续智能组卷
- **主观题两步流**：先写草稿要点，再展开参考答案自评「答对了/还不会」，作答记录可追溯回看
- **练习限时倒计时**：可开启时间限制，剩余 1 分钟高亮提醒
- **全科模考**：按章节权重加权随机抽题，模拟真实考试比例；带倒计时，归零强制交卷
- **答题卡回顾**：练习结束总结页逐题展示作答、正确答案、解析与用时，错题标红、对题标绿

#### 键盘流与主动回忆（网页端专属）

- **键盘选答**：练习中 `1–4` / `A–D` 直接选选项，`空格` / `Enter` 进下一题或揭晓答案
- **主动回忆遮挡**：开启后客观题选项先模糊遮挡，按 `空格` 揭晓，先凭记忆回想再看选项

#### 错题与校订

- **智能错题本**：答错题自动归类，按错因（5 类）筛选分组，支持导出 PDF 打印
- **薄弱度排序**：按错误频次降序排列，seed 种子确保可复现
- **章节归类**：手动指派章节归属，辅助题库维护
- **AI 复核**：自动检测解析过短或缺失答案的题目，供人工复核

#### 掌握证据（V1.6.0）

- **证据链**：每次作答按独立性归类——独立做对 / 提示后做对 / 从未独立做对；错题复习重做原题与主观题自评不计独立
- **可追溯**：点任一档数字，列出支撑它的题目与最近 8 次作答轨迹（日期 + 独立 / 提示 / 蒙对 / 答错）
- **考前风险清单**：按权重、缺证据、间隔、错题堆积排 Top 10，点一行看这一章凭什么排在这
- **可打印报告**：证据总览 + 考点分布 + 风险 Top 10 + 口径说明，可打印或存 PDF
- **旧数据兼容**：升级前的作答单列「旧记录」，不并入三档、不误判为从未独立做对

#### 知识管理

- **知识卡片**：按章节组织考点，支持收藏标记、搜索与到期复习提醒
- **知识图谱**：可缩放平移的图形化知识图谱导航
- **备课模块**：十二要素教案编辑器 + 模板库（科一/科二/科三模板）+ 课标库/教材库上传引用
- **科三教学设计训练**：抽题写简案，六维评分（目标/过程/策略/评价/重难点/板书）
- **知识库 AI 自测**：每张知识卡一键生成 3 题，判分留痕

#### AI 辅助（可选，需联网）

- **AI 讲评**：练习结算页可生成错因分析 + 纵向回顾（历史正确率、同类对比、薄弱提示）
- **AI 出题**：基于已有知识点生成新题辅助练习
- **多服务商支持**：DeepSeek / OpenAI / Moonshot，配置 API Key 后使用
- **离线兜底**：无 Key 时自动降级，不予联网报错，展示通用备考建议

#### 文档解析

- **PDF/Word 解析**：课标库 / 教材库上传支持 `.docx`（mammoth 解析）和 `.pdf`（pdf.js 解析），运行时按需加载，离线环境降级为手动粘贴

#### 多端同步

- **WebDAV 同步**：与安卓端「综合教资备考平台」数据互通，支持仅上传/仅下载/双向合并三种方向
- **加密传输**：AES-GCM 零知识加密（SYNCPKG1 格式），服务器不可读
- **离线备份**：导出同步包文本，换设备粘贴导入即可合并

---

### 界面概览

本应用为单文件网页，包含「今日 / 练习 / 统计 / 知识库 / 备课 / 设置」等视图。运行效果见在线 Demo：https://badcodez.github.io/Jiaozi-Practice-Platform/

---

### 下载与安装

#### 下载

- **单文件**：从 [Releases 页面](https://github.com/BadCodeZ/Jiaozi-Practice-Platform/releases) 下载 `综合教资备考工作台.html` 一个文件即可（约 3.47 MB）。
- **在线使用**：直接访问 https://badcodez.github.io/Jiaozi-Practice-Platform/ （GitHub Pages 托管，无需下载）。

#### 三种运行方式

1. **双击打开**：直接双击 `综合教资备考工作台.html`，用 Chrome / Edge 打开即可使用。
   - 注意：`file://` 协议下浏览器通常不持久化 `localStorage`，进度可能丢失，仅适合临时预览。
2. **本地静态服务（推荐，数据持久化）**：在文件目录起一个静态服务，通过 `http://` 访问，即可正常读写本地数据并启用 PWA 离线缓存。
3. **添加到主屏幕（PWA）**：通过 http(s) 访问后，浏览器「分享 → 添加到主屏幕」，获得类原生 App 体验与离线能力。

#### 版本更新（覆盖升级）

用同名新版 `综合教资备考工作台.html` 覆盖旧文件即可，**不会清空用户数据**——浏览器 `localStorage` 中的 `artwb_v2_data` 独立于 html 文件，用户记录全部保留。

---

### 本地运行与质量门禁（源码）

本应用为**单文件 HTML，免构建**——所有 CSS/JS/数据均内联，无打包步骤。

#### 本地预览

```bash
# 1. 克隆仓库
git clone https://github.com/BadCodeZ/Jiaozi-Practice-Platform.git
cd Jiaozi-Practice-Platform

# 2. 本地静态托管（任选其一）
python -m http.server 8080
# 然后访问 http://localhost:8080/综合教资备考工作台.html

# 或直接双击 综合教资备考工作台.html（file:// 仅预览）
```

#### 质量门禁

仓库内置 `gate.js` 二十八项门禁（语法 / 渲染 / 关键函数 / 数据一致性 / 各版本行为回归等）。修改源码后建议本地跑一遍：

```bash
node gate.js   # 期望输出 30/30 全绿
```

> 说明：题库与知识库内置在 html 内联数据中，不随 WebDAV 同步包导出；AI Key 存于独立键 `ai_key`，不进备份、不同步。

---

### 快速上手

#### 三步开始

1. **设置目标日**：首页点击「设置目标日」，选择笔试日期，首页出现倒计时。
2. **开始练习**：首页点击「开始练习」（默认随机全科 20 题），或进入「练习」选项卡选择模式/题量/科目。
3. **复习错题**：答错题自动进入「错题本」，在「统计 → 错题」查看，或「练习 → 仅复习」按间隔重练。

#### 数据迁移（换设备）

旧设备导出 → 新设备导入，两步完成：

1. 旧设备：设置 → 数据同步 → 「导出同步包」 → 复制文本
2. 新设备：打开工作台 → 设置 → 数据同步 → 「导入同步包」 → 粘贴文本 + 输入口令 → 解密合并

---

### 技术架构

#### 应用架构

```
┌──────────────────────────────────────────────────────────────┐
│                       Presentation Layer                      │
│  单文件 HTML · 内联 CSS/JS · 自绘 SVG 图标系统                  │
│  SPA 视图状态机（今日/练习/统计/知识库/备课/设置）             │
├──────────────────────────────────────────────────────────────┤
│                        Logic Layer                            │
│  练习引擎 · 错题归因(5类) · 间隔复习 · 弱章评分                  │
│  同步合并引擎 · AI Provider 适配 · 文档解析(pdf.js/mammoth)     │
├──────────────────────────────────────────────────────────────┤
│                         Data Layer                            │
│  localStorage(artwb_v2_data) · IndexedDB(原文)                │
│  WebDAV Client · SyncCrypto(AES-GCM, SYNCPKG1)                │
└──────────────────────────────────────────────────────────────┘
```

#### 技术栈

| 类别 | 技术选型 |
|------|----------|
| 语言 | HTML5 / CSS3 / 原生 JavaScript（ES2020） |
| 架构 | 单文件 SPA · 视图状态机 |
| 数据持久化 | localStorage（`artwb_v2_data`）+ IndexedDB（原文） |
| 离线 | PWA Service Worker（`artwb-v29`） |
| 同步 | WebDAV + AES-GCM（`SYNCPKG1`） |
| AI | Fetch → DeepSeek / OpenAI / Moonshot |
| 文档解析 | pdf.js / mammoth（按需加载） |
| 构建 | 无构建，单文件双击即运行 |

---

### 技术规格

| 项目 | 值 |
|------|------|
| 主文件 | `综合教资备考工作台.html` |
| 大小 | 3.47 MB（3472042 字节） |
| MD5 | `c479a87d781fef8bf1d4ca68716f5714` |
| 对外版本 | V1.8.0（内部 meta 2.0） |
| SW 版本 | `artwb-v29` |
| 内置题量 | 4,780 道 |
| 科三学科 | 17 个 |
| 数据键名 | `artwb_v2_data`（localStorage） |
| 同步格式 | `SYNCPKG1`（AES-GCM） |
| AI Key 存储 | 独立键 `ai_key`，不进同步包、不随备份外泄 |
| 设计主题 | 宣纸 / 水墨 / 青绿 / 朱砂印章 |

---

### 数据安全与隐私

- **零服务器数据收集**：所有练习记录、错题、自建题、备课数据只存于本机浏览器 `localStorage`，不上传任何第三方服务器。
- **AI Key 单独存储**：API Key 独立存储于 `ai_key`，不进入同步包，不随备份外泄。
- **同步端到端加密**：WebDAV 同步采用 AES-GCM 零知识加密，同步服务方不可读取数据内容。
- **最小权限原则**：网页应用不申请任何系统权限；PWA 仅在使用「添加到主屏幕」时由浏览器托管，无额外授权。

---

### 常见问题

#### 安装与运行

- **打开后白屏**：请用 Chrome / Edge 打开。若之前访问过旧版本，硬刷新一次（Ctrl+Shift+R）以绕过旧 PWA 缓存。
- **`file://` 下数据没保存**：`file://` 协议浏览器通常不持久化 `localStorage`。请通过本地静态服务（如 `python -m http.server`）或 http(s) 托管访问。
- **微信内打不开/功能异常**：微信内浏览器功能受限。请用系统浏览器打开并「添加到主屏幕」。

#### 数据与备份

- **数据丢失怎么办**：只要未清缓存、未换浏览器，记录都在 `localStorage`。丢失请用「导入同步包」恢复。
- **换电脑如何迁移**：用导出/导入同步包或 WebDAV 互通，无需重练。
- **覆盖升级会清数据吗**：不会，用户数据存于 `localStorage`（`artwb_v2_data`），与 html 文件独立，覆盖同名 html 保留全部进度。

#### 功能相关

- **AI 功能无法使用**：确认已在设置页配置服务商和 API Key。无 Key 时自动使用离线通用备考建议兜底。
- **是否需要联网**：核心刷题/错题/模考/备课/知识库全部离线；仅 AI 讲评/出题/帮手/WebDAV 同步需联网。
- **如何切换科三学科**：设置中切换学科，题库和知识图谱随当前科三学科隔离。
- **PDF/Word 解析失败**：离线环境自动降级为手动粘贴。CAJ 文件请先转 PDF。

---

### 版本历史

#### V1.8.0 — 默写（要点提取训练）

- 一块内核两个数据源：主观题答案（597 道，分号分句，占卷面 72% 分值）+ 知识卡内容（顿号列举），合计 613 条 / 2433 个要点
- 三关递进：认 → 填 → 默；一条连续两次过关才升级；默写漏点不降关（退回去等于放水，缺口还在）
- 挖空取尾部实词（「组织者」「面向全体」），保留前缀线索；纯实词列举项留首字，不至于整条露出答案
- 逐点记账：命中清零、连续漏两次进「漏点清单」，考前只刷缺口；漏点扫描走用户记录而非题库池，题库重导入不会失联
- 选题：漏点 > 到期 > 未到默写关 > 未接触，按章节权重叠加确定性抖动；按科目均衡，不让科三 511 道主观题挤掉科一科二
- 入口：底栏「题库」让位「默写」（题库仍在顶栏胶囊与更多抽屉），首页倒计时下加一条每日入口
- 边界：空提交不记账（防手滑把一串要点记成漏点）；单字要点不挖空
- 门禁扩至 30 项

#### V1.7.0 — 数据主权（导出的东西能验、能合、能改）

- 备份带指纹：题库关键字段 / 作答记录 / 复习日期 / 校订各一枚 16 位指纹；导出时写入文件，导入时重算对照，不一致就明说
- 导入分两路：按文件覆盖（二次确认，逐项写明会丢什么）或合并（先看差异再决定）
- 合并按题目 id + 最后修改时间取较新；判不出新旧的进「待裁决」，逐条标出差在哪个字段（错题标记 / 三跳进度 / 作答次数…），默认保留本机
- 校订包：`S.corrections` 单独成文件，可只登记或写回题库；写回后判题立刻按订正答案算
- 修复：只改了复习档位与下次日期的内置题此前不入存档，刷新后 `dueCards()` 当天到期清单丢失
- AI Key、WebDAV 口令、同步配置永不进导出文件
- 门禁扩至 29 项

#### V1.6.0 — 掌握证据链（「你凭什么说我会了」）

- 每次作答按独立性记账：独立做对 / 提示后做对 / 从未独立做对；错题复习重做原题、主观题自评不计独立
- 三档数字可点开，落到具体题目与最近 8 次作答轨迹（日期 + 独立 / 提示 / 蒙对 / 答错）
- 考前风险清单 Top 10：考纲权重 × 缺独立证据 × 距上次独立做对多久 × 错题堆积；只列练过的考点
- 可打印掌握报告：证据总览 + 考点分布 + 风险 Top 10 + 口径说明
- 升级前的作答单列「旧记录」，不并入三档、不误判为从未独立做对
- 门禁扩至 28 项

#### V1.5.2 — 错题三跳（原题做对不算会）

- 错题本里的题重做原题不再解除：原题刚做过、认得题面就能选对，那不算掌握
- 三跳闭环：标注错因 → 看同章知识卡 → 换一道同章的题当场做对；通过才移出错题本并按间隔排下次，做错退回补知识、明天再来
- 三跳进度跨会话保留（列表标「三跳 x/3」），结算页单列「答对了，但还没算过」并提供入口
- 变式题优先同考点、同小节，已试过的题不重复抽；同章没有新题就不硬凑
- 门禁扩至 27 项

#### V1.5.1 — 五档条形配色与题量对齐

- 五档条形重做配色（灰 / 琥珀 / 蓝 / 亮绿 / 深绿）：原「未接触」档与空轨道几乎同色，18 个考点填满整条却看着像空的
- 首页「今日建议」题量改为与 7 天路径同一份配额，消除 20 / 21 并排
- 统计页只列 8 个考点时写明还有几个未列出
- 门禁仍为 26 项

#### V1.5.0 — 备考诊断 / 本周路径 / 主观题采分点

- 备考诊断：五档掌握度（未接触 / 听过 / 会做 / 稳固 / 精通），判据为覆盖率 × 正确率 × 复习档位
- 本周路径：7 天计划按考纲权重与缺口排序，一键按当天配额组题，到期复习优先
- 主观题采分点：要点逐条给分、满分可改、得分与丢分点按章节累计
- 门禁扩至 26 项

#### V1.4.1 — 练习结算重构 / 复习闭环 / 沉浸式练习

- 练习：三层设置、加权抽样、科目穿插、主观题三模态、断点续练；结算页配置回显与操作前置（V1.4.1–V1.4.6）
- 错题本：遗忘曲线队列 + 信息架构重排；知识库到期翻卡；首页待办题目与知识卡合并（V1.4.7–V1.4.10）
- 联动复习：答错题拉知识卡、AI 自测排期；沉浸式练习锁定切页（V1.4.11–V1.4.13）
- 内置题量扩充至 4,780 道；更新弹窗文案整合为 7 条主题

#### V1.3 — 可视化仪表盘与弱项专项

- 今日视图重构为可视化仪表盘（正确率环 / 指标卡 / 7 天趋势 / 今日节奏 4 步清单 / 薄弱章节条形图）
- 弱项专项一键包（自动聚合前 3 弱章 × 15 题，零新增配置）
- 更新弹窗同步至 V1.3

#### V1.2 — 体验增强与质量校正

- 练习限时倒计时、键盘流选答、主动回忆遮挡
- 答题总结「答题卡回顾」逐题回顾
- 知识库 AI 自测（每张卡 3 题判分留痕）
- 学习仪表盘：每日回顾卡片 + 统计周报
- 首页去重（去掉与统计页重复的累计统计）
- 题库数据校正（答案/解析/章节归类）
- 更新弹窗（首次打开提示，按版本号「不再提醒」）

#### V1.1 — 稳定发布版

- 单文件离线工作台基础能力：练习系统（随机/按科目/章节/薄弱优先/仅复习）、智能错题本、全科模考、知识卡片、备课模块、AI 讲评/出题、WebDAV 多端同步、知识图谱。

---

### 贡献指南

欢迎提交 Issue 或 Pull Request。请确保：

1. 提交 Issue 前搜索是否已有类似问题
2. 描述清晰，包含复现步骤（如适用）
3. 代码提交前通过 `node gate.js` 质量门禁（30/30 全绿）

---

### 许可证

```
Copyright 2026 BadCodeZ

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## English

### Overview

**Jiaozi-Practice-Platform** is an **offline-first single-file web app** for Chinese Teacher Certification (教师资格证) exam preparation. It runs entirely in your browser — no installation, no registration, no server required. All your study data stays on your own device.

| Item | Value |
|------|-------|
| Release | V1.8.0 (meta 2.0) |
| Main File | `综合教资备考工作台.html` (3.47 MB) |
| File Integrity | MD5: `c479a87d781fef8bf1d4ca68716f5714` |
| Built-in Questions | 4,780 (covering Subject 1/2 all chapters + Subject 3 across 17 subjects) |
| Platform | Any modern browser (Chrome/Edge recommended); installable as PWA |
| Network | Core features are fully offline; only AI commentary, AI generation and WebDAV sync require internet |
| Source Code | Single-file HTML, fully open source |
| Author | BadCodeZ |

### Related Projects

- **Android App**: `jiaozi-android` — Mobile companion with native features, data-compatible with this web app
  - Repository: https://github.com/BadCodeZ/jiaozi-android
  - Releases: https://github.com/BadCodeZ/jiaozi-android/releases

### Key Features

- **Practice Modes**: Random, by subject, by chapter, weak-point priority, error-only review (10/20/30/50 questions)
- **Instant grading**: Tap an option to see the correct answer immediately; wrong answers require an error-cause tag (≥1, semi-forced) for smart regrouping
- **Subjective two-step flow**: Draft key points first, then reveal the reference answer and self-rate
- **Timed practice**: Optional countdown with last-minute highlight to train exam pacing
- **Mock exams**: Weighted random sampling based on chapter importance
- **Answer-card review**: Post-practice summary shows each answer, correct key, explanation and time spent; wrong in red, right in green
- **Keyboard flow**: `1–4` / `A–D` to answer, `Space` / `Enter` for next; "active recall" mode hides options until revealed
- **Smart error tracking**: Auto-categorize mistakes with 5 error types, weighted review sessions
- **Recall training (V1.8.0)**: Subjective answers and knowledge cards are already lists of key points (semicolon-separated for questions, enumeration-separated for cards). This release turns them into trainable units through three gates — **recall** (hide the points, think first, then mark each one remembered / forgotten), **fill** (cloze the key word), and **write** (blank sheet, write every point from memory, scored by character coverage). A unit must pass twice in a row to advance, and a write-stage miss never downgrades the gate: stepping back to an easier mode would let the gap survive. Points missed twice in a row land in a leak list that becomes the only thing to practise before the exam. Rationale: scoring only happens *after* something has been written and cannot fix "I can't even start", while reading a model answer only trains recognition, never retrieval — and the exam tests retrieval.
- **Data sovereignty (V1.7.0)**: Exports carry a content fingerprint (question key fields / answer records / review dates / corrections) that is recomputed on import and shown side by side, so "same data" is verifiable instead of assumed. Import now offers merge as well as replace: newer wins by id + last-modified time, and anything that cannot be ordered (both devices touched it the same day) lands in a review list with the differing field spelled out — local is kept by default, never silently overwritten. A separate revision pack lets someone else import your corrected answers, optionally writing them back into the question bank so grading follows the fix.
- **Evidence chain (V1.6.0)**: Every attempt is booked by independence — independent correct / correct after a hint / never independent. Only unaided first-try hits count as hard evidence; redoing the original wrong question and self-rated subjective answers do not. Click any tier to see the backing questions and their last 8 attempts, plus a top-10 pre-exam risk list and a printable mastery report.
- **Knowledge cards**: Chapter-based review cards with bookmarking and spaced-repetition reminders
- **Knowledge graph**: Zoomable, pannable knowledge graph navigation
- **AI self-quiz on cards**: Generate 3 quiz questions per card, auto-graded and logged
- **Lesson planning**: Built-in 12-element lesson plan editor with template library
- **AI commentary** (optional): Integration with DeepSeek / OpenAI / Moonshot for question explanations
- **WebDAV sync**: Encrypted cross-device sync with the Android app (AES-GCM)

### Download & Install

Download the single file `综合教资备考工作台.html` from the [Releases page](https://github.com/BadCodeZ/Jiaozi-Practice-Platform/releases), or use the live Demo at https://badcodez.github.io/Jiaozi-Practice-Platform/.

**Run**:
1. Double-click the HTML file (preview only under `file://`, data may not persist)
2. Or serve locally: `python -m http.server 8080` then open `http://localhost:8080/综合教资备考工作台.html` (recommended, data persists)
3. Or add to Home Screen via browser share menu to get PWA offline support

Upgrading: overwrite the old HTML with the new same-named file — your `localStorage` data (`artwb_v2_data`) is preserved.

### Run from Source

```bash
git clone https://github.com/BadCodeZ/Jiaozi-Practice-Platform.git
cd Jiaozi-Practice-Platform
python -m http.server 8080
```

Quality gate (after edits): `node gate.js` (expect 30/30 green).

### Technical Spec

| Item | Value |
|------|-------|
| Main file | `综合教资备考工作台.html` |
| Size | 3.47 MB (3472042 bytes) |
| MD5 | `c479a87d781fef8bf1d4ca68716f5714` |
| Release | V1.8.0 (meta 2.0) |
| SW | `artwb-v29` |
| Built-in questions | 4,780 |
| Subject 3 tracks | 17 |
| Data store | localStorage (`artwb_v2_data`) + IndexedDB |
| Sync format | `SYNCPKG1` (AES-GCM) |

### Version History

#### V1.8.0 — Recall training (pull the points out of your head)

- One engine, two sources: 597 subjective answers (semicolon-separated points, 72% of the exam's marks) plus knowledge-card contents (enumeration-separated) — 613 items / 2,433 points in total
- Three gates: recall → fill → write; a unit needs two consecutive passes to advance
- A write-stage miss never downgrades the gate — falling back would let the gap survive
- Cloze targets the trailing content word and keeps the head as a cue; pure enumeration items keep their first character
- Per-point ledger: a hit clears the miss streak, two consecutive misses enter the leak list — the only thing to revise before the exam
- Leak scan walks the user record rather than the question pool, so re-importing a bank never loses it
- Selection: leak > due > not-yet-writing > untouched, weighted by chapter importance with a deterministic jitter, balanced across subjects so 511 科三 items cannot crowd out the other two
- Entry: the bottom bar trades 题库 for 默写 (the bank stays in the top capsule and the more drawer), plus a daily strip on the home screen
- Empty submits are not booked (a stray tap would otherwise log a chain of fake leaks)
- Quality gate extended to 30 suites

#### V1.7.0 — Data sovereignty (verify, merge, correct)

- Backups carry a 16-hex fingerprint over four sets: question key fields, answer records, review dates, corrections. Recomputed and compared on import, so "same data" is provable
- Import offers replace (with an explicit warning of what will be lost) or merge (see the diff first)
- Merge picks the newer side by id + last-modified; anything that cannot be ordered goes to a review list that names the differing field (wrong-answer flag / three-hop stage / attempt counts), local kept by default
- Revision packs: corrections exported as a small standalone file, optionally written back into the question bank so grading follows the fix
- Fixed: built-in questions whose review level/next date changed (but never entered the wrong book) used to be dropped from storage, emptying the due list after a reload
- AI keys, WebDAV passwords and sync config never enter any exported file
- Quality gate expanded to 29 checks

#### V1.6.0 — Mastery evidence chain ("prove that I really know it")

- Each attempt is booked by independence: independent correct / correct after a hint / never independent. Redoing the original wrong question and self-rated subjective answers are not independent
- Click any tier to see the backing questions and their last 8 attempts (date + independent / hinted / guessed / wrong)
- Pre-exam risk top 10: syllabus weight x missing evidence x staleness x wrong-book load; practised chapters only
- Printable mastery report: evidence overview + chapter distribution + risk top 10 + methodology notes
- Legacy attempts (pre-upgrade, accuracy only) are listed as "old records" and never counted as "never independent"
- Quality gate expanded to 28 checks

#### V1.5.2 — Three-hop wrong-answer loop (redo is not mastery)

- Reworking the original question no longer clears a wrong answer: it was just seen, so recognizing the wording is not mastery
- Three hops: label the error cause -> read the same-chapter knowledge card -> solve a *different* question from that chapter; pass to clear it and schedule the next interval, fail to fall back and retry tomorrow
- Progress persists across sessions (shown as "hop x/3" per row); the summary page lists "answered right, not yet proven" with a one-tap entry
- Variants prefer the same exam point and section, never repeat a tried question, and are skipped rather than faked when a chapter runs out
- Quality gate expanded to 27 checks

#### V1.5.1 — Bar palette and quota alignment

- Mastery bars recolored (grey / amber / blue / light green / deep green): the "not started" fill was nearly identical to the empty track, so a full bar looked empty
- Daily goal now derives from the same quota as the 7-day path (previously 20 vs 21 shown side by side)
- Stats page states how many chapters are left out of the short list
- Quality gate stays at 26 checks

#### V1.5.0 — Diagnostic mastery, 7-day path, subjective rubric scoring
- Diagnostic: five mastery levels per chapter (untouched / heard / can-do / solid / mastered) from coverage x accuracy x review level, not a single accuracy figure
- 7-day path: a weekly plan of 2-3 chapters per day weighted by syllabus and gaps; one click builds that day's set; due review takes day 1 first
- Subjective rubric: per-point scoring with editable full marks, "rubric score X / Y" after checking answers, missed points aggregated by chapter
- Quality gate expanded to 26 checks

#### V1.4.1 — Practice / settlement rebuild, spaced-review loop, immersive practice
- Practice: 3-layer setup, weighted sampling, interleaved subjects, three subjective modes, resumable sessions; settlement config recall and front-loaded actions (V1.4.1–V1.4.6)
- Wrong book: forgetting-curve queue and IA rework; knowledge-card due review; home to-do merges questions and cards (V1.4.7–V1.4.10)
- Linked review: wrong answers pull knowledge cards; AI self-quiz drives scheduling; immersive practice locks navigation (V1.4.11–V1.4.13)
- Built-in questions expanded to 4,780; update popup condensed to 7 topics

#### V1.3 — Visual dashboard & weak-focus pack
- Today view rebuilt as a visual dashboard (accuracy ring / metric cards / 7-day trend / 4-step daily rhythm / weak-chapter bars)
- One-tap weak-focus pack (auto-aggregates bottom-3 weak chapters × 15 questions, zero new config)
- Update popup bumped to V1.3

#### V1.2 — Enhancement & fixes
- Timed practice, keyboard answering, active-recall blur
- Answer-card review on summary
- AI self-quiz on knowledge cards (3 questions, graded & logged)
- Dashboard: Daily Review card + weekly stats report
- Home cleanup (removed duplicate cumulative stats)
- Question-bank fixes (answers/explanations/chapter mappings)
- Update popup on first launch (per-version "don't show again")

#### V1.1 — Stable release
- Core offline workbench: practice system, smart error notebook, mock exams, knowledge cards, lesson planning, AI commentary/generation, WebDAV sync, knowledge graph.

### License

```
Copyright 2026 BadCodeZ
Licensed under the Apache License, Version 2.0.
```

---

**综合教资备考工作台**  
作者：BadCodeZ  
仓库：https://github.com/BadCodeZ/Jiaozi-Practice-Platform  
相关安卓端：https://github.com/BadCodeZ/jiaozi-android  
在线使用：https://badcodez.github.io/Jiaozi-Practice-Platform/
