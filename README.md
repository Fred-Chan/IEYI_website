# IEYI China 官方网站 (IEYI_website)

International Exhibition for Young Inventors (IEYI) 国际青少年创新发明展官方网站

## 项目简介

本仓库为 IEYI 中国区活动官网：

- **首页**：IEYI China 2027（2027年2月16–17日，北京国家速滑馆"冰丝带"，暂定），报名窗口 2026年11月20日 – 12月31日，详见 `/index.html`（内容依据《IEYI-2027-China-Program-Book》）
- **归档**：IEYI 2026 北京（2026年7月27–30日，水立方）完整站点与获奖结果，位于 `/2026-ieyi/` 子目录

使命：**"IEYI + ITCCC: Inspiring Teenagers to Create, Cooperate and Contribute"**

## 网站结构

```
IEYI_website/
├── index.html                        # 2027 主页（IEYI China 2027）
├── IEYI-logo.png                     # IEYI 标志
├── vercel.json                       # Vercel 重写规则（/awards、/2026）
├── 2026-ieyi/                        # 2026 年活动归档（完整保留）
│   ├── index.html                    # IEYI 2026 北京主页
│   ├── IEYI2026_awards.html          # 2026 获奖结果查询页（178 个获奖项目）
│   ├── IEYI-logo.png
│   ├── 水立方夜景.jpg
│   ├── assets/                       # 活动照片与获奖项目图片
│   └── *.pdf                         # 2026 报名指南与规则手册
└── DEPLOYMENT_GUIDE.md / README.md
```

## 页面内容（2027 主页）

1. **About** — IEYI 简介（2004 年创立于东京、约 40 个成员国家与地区、已举办 22 届）、成员列表、历届举办地、中国代表团历届战绩、IEYI 2026 北京回顾
2. **Awards** — 中国展奖项设置（金/银/铜/优秀奖/参与奖比例）、专项奖与特别奖、晋级国际展规则（前 10%）
3. **Entry Requirements** — 基本要求、发明类六大类别、艺术作品类（主题"Science of Tomorrow"）、组别与参赛形式、材料与规格、提交清单
4. **Judging** — 发明类评分标准（Creativity 40% / Marketability 30% / Usability 30%）、艺术类评分标准
5. **Schedule** — 重要日期与日程（2027年2月15–18日）、比赛场地
6. **Registration** — 报名方式（经 IEYI China 认证合作方）、参赛资格（6–19 岁）、报名限制（共 300 项、每国家/地区不超过 10 项）、报名费（每国家/地区前 3 队免费，超出每队 150 美元）

## 技术栈

- **HTML5** + **Tailwind CSS（CDN）** + **Google Fonts (Inter)**
- 纯静态网站，无构建步骤，主题色采用 IEYI 品牌青色（`brand`）与橙色（`accent`）

## 本地开发

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000
# 2026 归档：http://localhost:8000/2026-ieyi/
```

## 部署

Vercel 自动部署（推送到 GitHub main 分支后生效）。详细步骤见 [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)。

快捷路由（`vercel.json`）：
- `/awards` → `/2026-ieyi/IEYI2026_awards.html`（2026 获奖结果）
- `/2026` → `/2026-ieyi/index.html`（2026 活动主页）

## 联系方式

- **联系表单**：https://shuju.itccc.org.cn/f/I77TUK
- **主办方**：IEYI China Organizing Committee · ITCCC Innovative Education

## 版权信息

© 2027 IEYI China Organizing Committee. All rights reserved.
