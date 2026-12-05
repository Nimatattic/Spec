# 云矩数阁规范（Nimatattic Standards）

云矩数阁网络科技（贵州省）有限责任公司（Nimatattic）的规范中心文档仓库。
上线地址：<https://docs.nimatattic.com/nimatattic/standards>，部署平台为 [Pandecta](https://docs.nimatattic.com/guide)。

## 本站约定什么

| 类别 | 目录 | 管什么 |
|---|---|---|
| 产品规范 | `docs/product/` | 云矩数阁及其附属单位的、我司有交互与外观定义权的产品，在视觉、交互、组件、无障碍、文案、交付与平台适配上的一致要求 |
| 员工行为规范 | `docs/staff/` | 我司员工在职业行为、信息安全、工程协作、对外沟通与举报申诉上的准则 |
| 对外合作规范 | `docs/partners/` | 我司与供应商、渠道、联合运营方、数据合作方合作时的分级、合同、数据边界、外包与退出要求 |

## 仓库结构

```text
.
├── pandecta.yaml     站点声明（仓库里有且只有这一份）
├── docs/             默认语言（zh-CN）内容
│   ├── index.md      首页
│   ├── about.md      定位、适用范围与语气等级
│   ├── product/      产品规范
│   ├── staff/        员工行为规范
│   ├── partners/     对外合作规范
│   ├── glossary.md   术语表
│   ├── changelog.md  修订记录
│   └── contributing.md
└── public/img/       静态资源与艺术资产
```

页面 URL 由文件路径推出：`docs/product/interaction.md` → `/standards/product/interaction`。
本仓库是**文档独立成仓**，整仓就是文档站，因此 `pandecta.yaml` 放在仓库根。

## 写作约定

- 每个页面顶部写 frontmatter，字段只用白名单里的：`title`、`description`、`order`、
  `hidden`、`draft`、`banner`、`bannerTitle`、`contributors`。写别的字段不会生效。
- 正文第一个 H1 与 frontmatter 的 `title` 必须一致。
- 站内链接一律写相对 `.md` 路径（如 `./interaction.md`、`../staff/reporting.md`），
  构建器会重写成最终 URL，换 `basePath` 也不会坏。
- 图片放在 `public/` 下，正文里用绝对路径引用（如 `/img/palette.png`）。
- 只用 CommonMark + GFM；不写原始 HTML、脚注、定义列表、`[TOC]`；每个代码块都要标语言。
- 语气只用四级：必须 / 应当 / 可以 / 不得，定义见 `docs/about.md`。

更细的写法要求（frontmatter、链接、图片、语气）见站内 [参与与提交](https://docs.nimatattic.com/nimatattic/standards/contributing)。

## 构建与发布

构建由 Pandecta 平台完成，过程**不执行仓库里的任何代码**，因此本仓库不含
`package.json`、构建脚本与插件，也不提交 `dist/`、`node_modules/` 等产物。
推送后由平台构建并发布；页脚「最近更新」取的是 commit 时间。
