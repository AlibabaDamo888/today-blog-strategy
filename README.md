# today-blog-strategy

```yaml
skill: blog-strategy
repo: https://github.com/AlibabaDamo888/today-blog-strategy
for: Today (todayai.cn) local skill
category: writing
what: "博客内容战略：受众分群、3–5 根内容支柱与主从簇、竞争缺口、被 AI 引用机会地图、可量化指标与 90 天路线图。"
use_when:
  - "要定博客写什么方向"
  - "搭表格和内容支柱"
  - "做 90 天内容计划"
not_for:
  - "具体某一篇的选题（用 blog-outline）"
  - "发稿日程"
triggers:
  - "博客内容战略"
  - "内容支柱怎么定"
  - "博客该写什么"
  - "做个三个月内容规划"
skill_path: ~/.today/skills/user/blog-strategy/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-blog-strategy.git ~/.today/skills/user/blog-strategy
commands:
  - "读 references/upstream-skill.md 的完整流程（AgriciDaniel/claude-blog）"
input: "业务、产品、目标与已有内容"
output: "博客战略（受众、支柱、簇、缺口、指标、90 天路线）"
runtime: "纯提示词"
upstream: https://github.com/AgriciDaniel/claude-blog
upstream_stars: "3251"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)（2026-12-28：3251 ★ · MIT · 最近更新 2026-12-15）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-blog-strategy.git ~/.today/skills/user/blog-strategy
```

「帮我定博客的内容支柱和 90 天计划」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)

## 许可证

MIT，见 `LICENSE`。
