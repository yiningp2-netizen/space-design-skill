---
name: space-design
description: 空间/看板页面设计规范。建或改 Muse 空间、看板、仪表盘页面前，先选一套大厂设计语言（Linear/Notion/Stripe/Apple/Vercel），套其颜色/字阶/间距/组件 tokens 再写代码，避免临场发挥配色显土。来源 VoltAgent/awesome-design-md（MIT，134 个品牌）。
---

# 空间设计 Skill

## 什么时候用
- 新建或改版任何空间页面（NYN、求职看板、变现空间、零点映画、电视空间等）
- 做 HTML 样例、落地页、报表页
- 用户说页面不好看、没质感、要大厂味

## 选风格（先选再写代码）
| 场景 | 风格 | 文件 |
|---|---|---|
| 深色工作台/仪表盘/看板（默认） | Linear：深色克制、单一薰衣草蓝点缀 | references/linear.md |
| 浅色文档/笔记/清单 | Notion：暖白、柔和边框 | references/notion.md |
| 金融/数据/变现相关 | Stripe：干净专业、蓝紫渐变克制使用 | references/stripe.md |
| 极简展示/个人主页 | Apple：大留白、大字号 | references/apple.md |
| 开发者工具/黑白极简 | Vercel：黑白灰、发丝边框 | references/vercel.md |

其他品牌（134 个）按需从 GitHub 拉：
`https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<brand>/DESIGN.md`
拉下来存进 references/ 再用，不要凭记忆编 tokens。

## 用法
1. 读选定风格的 DESIGN.md：文件头 YAML 是 tokens（颜色 hex+角色、字号/字重/字距、圆角、间距），正文有 Colors/Typography/Layout/Components/Do's and Don'ts/Responsive 章节。
2. 把 tokens 逐字套进 CSS 变量，组件状态（hover/选中/禁用）按规范写。
3. 遵守该文件的 Do's and Don'ts 清单，这是质感的关键。
4. 交付前目检：对比度、间距节奏、标题负字距、边框是否发丝级。

## 坑
- 非官方提取、自标 alpha，个别数值可能与官网现版有出入，重要页面目检。
- 品牌定制字体不随文件提供，用系统字体替代（SF/PingFang/Inter）。
- 只借设计语言，不用品牌 logo/商标冒充。
- 各文件结构不完全统一，用前扫一遍章节；缺 Agent Prompt Guide 的自己补组件状态。
- 不装它的 CLI getdesign（有匿名遥测），直接下文件。

## 已验证样例
- 2026-12-14 Linear 风格 NYN 工作台样例：~/workspace/github-trials/awesome-design-md/nyn-linear-sample.html（画布 #010102、主色 #5e6ad2、卡片 #0f1011+边框 #23252a、圆角 12px），用户批准沉淀本 skill。
