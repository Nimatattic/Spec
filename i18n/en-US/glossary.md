---
title: Glossary
description: Bilingual definitions of the terms used throughout these standards, with fixed Chinese and English forms.
order: 90
---

# Glossary

This page defines the terms used repeatedly across these standards. Scope: everyone who reads, writes, or cites clauses from this site. The meaning of a term is determined by this page; where a project defines the same term internally, its definition must not conflict with this site.

## Usage Conventions

- When a term first appears on a Chinese page, give the Chinese and English forms, for example 设计令牌（design token）; afterwards use the Chinese term only. English pages use the English column.
- Use only the primary term given on this page for a concept; do not substitute synonyms, so that search and citations keep matching.
- Terms not listed here take their common industry meaning; where a fixed meaning is needed, propose an addition under [Contributing and Submitting](./contributing.md) rather than defining it ad hoc in a clause.
- Definitions explain only what a term is; the specific requirements are written on the corresponding standard page. This page does not create obligations.

## General and Governance

| Chinese term | English term | Definition |
|---|---|---|
| 规范 | standard | A checkable, uniform requirement for a class of work, made up of clauses. |
| 条款 | clause | An independent, citable requirement in a standard, usually one sentence expressing one tone level. |
| 基线 | baseline | The minimum requirement that must not be lowered; a project may be stricter, but must not be looser. |
| 例外 | exception | A one-off, time-limited permission to depart from a "must" or "must not" requirement. |
| 豁免 | waiver | A decision that a clause does not apply to a class of objects as a whole, for the long term; it must be confirmed through the governance process. |
| 偏离 | deviation | An approved difference between a deliverable or implementation and a standard clause or design baseline; it must record the clause, reason, period, approver, and review date item by item, and is not equivalent to a blanket waiver. |
| 评审 | review | A written judgment on a deliverable or proposed revision by a role with the corresponding responsibility. |
| 验收 | acceptance | The act of confirming that a deliverable meets the agreed requirements and may move to the next stage; it must be recorded. |
| 生效 | effective | The state in which a clause becomes binding, determined by its registration in the change log. |
| 废止 | repeal | A decision to stop applying a clause; it must state the replacement clause and the transition period. |
| 过渡期 | transition period | The window after a clause changes during which existing objects may complete remediation. |
| 规范负责人 | standard owner | The role responsible for interpreting, reviewing, and initiating revisions to one category of standards. |
| 〔治理小组〕 | Governance Group | The set of roles that confirms cross-category revisions, major exceptions, and dispute rulings. |

## Product and Design

| Chinese term | English term | Definition |
|---|---|---|
| 设计语言 | design language | The unified system of expression a product uses for color, type, spacing, graphics, and motion. |
| 设计令牌 | design token | A design decision such as color, type size, or spacing stored as a named variable and shared by design and code. |
| 语义令牌 | semantic token | A token defined by purpose on top of base values, such as primary text, secondary text, accent, surface, and divider; the same meaning takes different values in light and dark themes. |
| 组件 | component | A reusable interface unit with a fixed structure, states, and interaction rules. |
| 状态 | state | The form a component or page takes under particular conditions, such as default, hover, disabled, loading, or error. |
| 状态矩阵 | state matrix | A value table with states as rows and appearance and behavior dimensions as columns, giving background, text, border, cursor, and keyboard behavior for every cell; no cell may be empty. The component state set is fixed to default, hover, focus, active, disabled, loading, error, and selected. |
| 变体 | variant | A preset branch of the same component by size, level, or use, not an ad-hoc style override. |
| 交互模式 | interaction pattern | An operation flow and feedback approach used repeatedly for one class of task. |
| 无障碍 | accessibility | The design and implementation requirements that let users with different abilities and assistive technologies complete core tasks. |
| 对比度 | contrast ratio | The luminance ratio between foreground and background color, used to judge whether text and graphics are readable. |
| 焦点 | focus | The position currently operated by the keyboard or assistive technology; it must have a visible indication that does not rely on color. |
| 界面文案 | UI copy | The headings, buttons, hints, errors, and empty-state text that appear in an interface. |
| 设计交付 | design handoff | The process of handing implementable material from design to engineering, including annotations, tokens, components, and state descriptions. |
| 设计验收 | design acceptance | The act of checking an implementation against the deliverable checklist to confirm that it matches the design intent. |
| P0–P3 缺陷分级 | defect severity | Four levels of defect by impact: P0 — core flows cannot be completed or there is a data or security risk; fix immediately and block release. P1 — key flows work but are wrong, misleading, or have an obvious accessibility defect; fix within one business day and block release. P2 — non-core defects and copy or formatting errors; fix within the current version and do not block. P3 — experience improvements; schedule for a later version and do not block. |
| 响应式 | responsive | The ability of an interface to adjust its layout to the available width and input method. |
| 断点 | breakpoint | A preset width threshold that triggers a layout change. |
| 平台适配 | platform adaptation | The practice of adjusting interaction and presentation to platform differences such as Web, desktop, and mobile. |

## Staff Conduct and Information Security

| Chinese term | English term | Definition |
|---|---|---|
| 个人信息 | personal information | Information recorded electronically or otherwise that can identify a specific natural person, alone or in combination. |
| 敏感个人信息 | sensitive personal information | Personal information whose disclosure or misuse is likely to harm personal dignity or the safety of a person or their property. |
| 商业秘密 | trade secret | Technical and business information that is not public, has commercial value, and is protected by appropriate confidentiality measures. |
| 最小权限 | least privilege | Granting only the minimum access scope and the shortest duration necessary for the current work. |
| 双人复核 | dual control | A high-risk operation that must be confirmed separately by two people with the appropriate authority before it is executed. |
| 安全事件 | security incident | A security problem that has caused or may cause data disclosure, system intrusion, or service interruption. |
| 数据分级 | data classification | The practice of placing data into protection levels according to sensitivity and impact. |
| 举报 | report | The act of raising a suspected violation, illegality, or risk through a designated channel. |
| 申诉 | appeal | The right of a party to object to a conclusion and request a review. |
| 报复 | retaliation | Unfavourable treatment of a person because they reported, appealed, or cooperated with an investigation. |
| 利益冲突 | conflict of interest | A situation in which personal interests and company duties may influence each other. |
| 开源合规 | open source compliance | The practice of complying with license obligations when using, modifying, and distributing open source software. |

## External Cooperation

| Chinese term | English term | Definition |
|---|---|---|
| 合作分级 | partnership tier | The level assigned to a partnership according to impact, data contact, and brand exposure. |
| 准入 | onboarding | The process of confirming qualifications, security, and compliance before a partnership begins. |
| 尽职调查 | due diligence | The check of a partner's qualifications, capability, compliance, and risk profile. |
| 数据处理者 | data processor | A partner that processes data on our behalf and does not determine the purpose or manner of processing itself. |
| 数据共享 | data sharing | Providing a partner with access to data or a copy of it; the purpose, scope, and period must be explicit. |
| 品牌授权 | brand licensing | Written permission for a partner to use the Nimatattic name and marks within an agreed scope. |
| 知识产权 | intellectual property | The collective term for ownership of copyright, trademarks, patents, and technical results arising from a partnership. |
| 外包 | outsourcing | The practice of having part of the work performed by an external organization while we remain responsible for the outcome. |
| 供应商 | supplier | An external organization that provides products, services, or personnel. |
| 退出 | exit | Handover, data disposal, permission recovery, and archiving when a partnership ends. |
| 审计 | audit | An independent check of a partnership's process, data use, and contract performance. |
| 服务水平协议 | service level agreement | A contract annex that sets the service scope, quality metrics, and handling of breaches. |

## Documentation Site and Platform

| Chinese term | English term | Definition |
|---|---|---|
| Pandecta | Pandecta | The documentation platform that hosts this site; it reads only Markdown, static assets, and one site declaration. |
| 站点声明 | pandecta.yaml | The single configuration file in the repository, defining site identity, paths, theme, and navigation. |
| 页面元数据 | frontmatter | The YAML block enclosed by two delimiter lines at the top of each Markdown file. |
| 基础路径 | basePath | The site's root path under the domain, which determines the public address of every page and asset. |
| 静态资源 | static asset | A file such as an image placed under the public directory and published as-is. |

## Self-check

- [ ] A new term is given its Chinese form, English form, and a one-sentence definition.
- [ ] The definition introduces no new obligation and does not conflict with existing clauses.
- [ ] One concept uses only one primary term across the site.
- [ ] English spelling and the format of first appearance are consistent.
- [ ] When a term is deleted or renamed, every page citing it has been checked.

## Related Standards

- [About This Site](./about.md): tone levels and scope.
- [Contributing and Submitting](./contributing.md): the process for adding or revising terms.
- [Change Log](./changelog.md): the version corresponding to a terminology change.
