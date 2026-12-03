# 周易排盘源码｜八字、五行、紫微斗数与奇门遁甲资料

> 中文简体 · 中文繁體 · English 多语言产品与源码资料

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [产品页面](https://niubideren111.github.io/I-Ching-Divination-System/zh-cn/)


> **周易源码 · 易经源码 · 八字源码 · 八字排盘 · 紫微斗数 · 奇门遁甲 · 七政四余 · 大六壬**

这是一个以**浏览器端八字排盘**为核心的开源资料库。根目录 `index.html` 提供了一个可直接运行的排盘页面，包含四柱干支、十神、藏干、大运、流年等核心功能。`common.js`、`utils.js`、`timezone.js` 和 `canvas2image.js` 提供了完整的公共逻辑、时区处理与结果图片导出支持。

仓库同时整理了**紫微斗数、奇门遁甲、大六壬、七政四余**等扩展术数的接口文档、数据结构说明与产品界面截图，适合作为排盘类产品的架构设计与交互参考。

## 📖 目录导航 (快速开始)

建议按照以下顺序阅读核心资料：

1.  **运行核心排盘页面**：直接打开根目录 [`index.html`](./index.html) 体验八字排盘功能。
2.  **核心算法逻辑**：查看 [`common.js`](./common.js) 与 [`utils.js`](./utils.js) 了解四柱、十神、藏干的计算过程。
3.  **时区处理**：查看 [`timezone.js`](./timezone.js) 了解排盘中的时区与日期辅助逻辑。
4.  **扩展术数接口**：阅读 [`docs/algorithm_api.md`](./docs/algorithm_api.md) 了解紫微斗数、奇门遁甲等模块的数据结构。
5.  **产品设计参考**：查看 `Screenshots/` 目录下的界面截图，了解不同排盘产品的交互组织。

*(注：本仓库公开的核心可运行代码为八字排盘页面及其 JavaScript 辅助文件。紫微斗数、奇门遁甲等扩展术数在公开仓库中主要以接口文档和界面截图形式提供，用于架构参考，并非完整算法实现。)*


## 功能特性

| 功能 | 公开实现或资料范围 |
|---|---|
| 四柱八字排盘 | 年柱、月柱、日柱、时柱的网页展示入口 |
| 十神与藏干 | 四柱对应的十神、藏干信息区域 |
| 大运与流年 | 大运、流年及换运时间相关界面和数据展示 |
| 出生信息输入 | 日期、时间、性别等排盘参数入口 |
| 时区处理 | `timezone.js` 提供时区辅助资料 |
| 排盘结果导出 | `canvas2image.js` 提供 Canvas 图片导出支持 |
| 五行资料 | 五行数值表、说明文档和干支序 PDF |
| 紫微斗数资料 | `docs/algorithm_api.md` 中的接口与数据结构说明 |
| 奇门遁甲资料 | 文档中的时盘、局数和方位接口示例 |
| 七政四余资料 | 文档中的星曜排盘数据结构及产品截图参考 |
| 大六壬资料 | 产品界面截图及算法文档中的扩展模块说明 |
| 静态网页部署 | HTML + JavaScript，可按部署文档使用静态站点托管 |

## 技术组成与公开范围

| 层级 | 内容 |
|---|---|
| 页面层 | HTML、CSS、原生 JavaScript 八字排盘页面 |
| 工具层 | 公共函数、日期/时区辅助和 Canvas 图片导出 |
| 数据资料 | 五行数值、干支序和相关说明文件 |
| 接口文档 | 八字、紫微斗数、奇门遁甲、七政四余等数据结构示例 |
| 展示资料 | 八字、大六壬、流年及其他排盘界面截图 |

```mermaid
flowchart LR
  A[出生日期、时间、性别与时区] --> B[日期与时区辅助]
  B --> C[四柱干支计算与页面逻辑]
  C --> D[十神、藏干、大运与流年展示]
  D --> E[HTML 排盘结果]
  E --> F[Canvas 图片导出]
  G[算法接口文档] -. 扩展模块参考 .-> C
```

该流程图描述公开八字网页和辅助文件能够证明的数据路径。紫微斗数、奇门遁甲、大六壬和七政四余在公开仓库中主要属于接口文档或截图资料，不应据此宣称所有算法均已完整实现。


## 公开源码与资料
文件	说明
index.html	八字排盘网页（核心可运行入口）
common.js	公共 JavaScript 函数
utils.js	通用工具函数
timezone.js	时区处理辅助
canvas2image.js	Canvas 图片导出支持
docs/algorithm_api.md	扩展术数算法接口文档
五行数值328.xlsx / .docx	五行数值参考表
干支序v1.0.pdf	干支序参考文档



## 产品截图

| 八字与干支信息 | 大六壬界面参考 |
|---|---|
| ![周易八字排盘与干支信息页面](docs/assets/seo/i-ching-divination-system-01.jpg) | ![大六壬排盘表格页面](docs/assets/seo/i-ching-divination-system-02.jpg) |
| **流年数据列表** | **八字信息汇总** |
| ![流年信息与排盘数据列表](docs/assets/seo/i-ching-divination-system-03.jpg) | ![八字排盘信息汇总页面](docs/assets/seo/i-ching-divination-system-04.jpg) |

## 公开源码与资料

| 文件 | 说明 |
|---|---|
| [index.html](index.html) | 原有八字排盘网页 |
| [common.js](common.js) | 公共 JavaScript 文件 |
| [timezone.js](timezone.js) | 时区处理资料 |
| [canvas2image.js](canvas2image.js) | 画布图片导出文件 |
| [五行数值328.xlsx](%E4%BA%94%E8%A1%8C%E6%95%B0%E5%80%BC328.xlsx) | 五行数值表 |
| [docs/algorithm_api.md](docs/algorithm_api.md) | 已有算法接口文档 |

## 开始阅读

```bash
git clone https://github.com/niubideren111/I-Ching-Divination-System.git
cd I-Ching-Divination-System
```

## 常见问题

### 新增展示页会覆盖原排盘功能吗？

不会。产品展示页位于 docs/index.html，根目录的排盘 index.html 保留。

### 截图中的所有排盘算法都已公开吗？

当前公开入口以八字排盘页面和配套 JavaScript 为主；其他截图用于介绍产品界面范围。

## 后续资料完善方向

为每种已公开算法补输入、输出和测试样例；标明历法、时区和换日规则。不要用文化产品页面承诺预测效果。 后续更新还应加入版本化依赖清单、经过验证的构建或导入步骤、简明架构/产品流程图，以及能对应真实文件变化的版本记录。大型授权资源可放入 GitHub Releases 并提供校验值，不能提交密钥、生产地址或用户数据。

## 相关项目

- [Chess-and-Card-Game-Product-Design-Copy](https://github.com/niubideren111/Chess-and-Card-Game-Product-Design-Copy)

## 资料范围与许可

资料范围与许可
本仓库公开的核心可运行代码为八字排盘页面及其 JavaScript 辅助文件。紫微斗数、奇门遁甲、大六壬、七政四余等扩展术数在公开仓库中主要以接口文档和界面截图形式提供，用于架构与产品设计参考，并非完整的算法实现。

排盘规则涉及历法、时区、真太阳时、换日和流派差异，正式使用前需用权威历书及测试样例复核。本项目仅用于传统文化学习、软件架构研究和合法二次开发，不应将展示结果视为现实决策依据。

## 联系方式
- Telegram: [@fox_lovemyself](https://t.me/fox_lovemyself)
- GitHub: [I-Ching-Divination-System](https://github.com/niubideren111/I-Ching-Divination-System)
