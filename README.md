# wuzefang's Claude Skills

A small marketplace of shareable [Claude Code](https://claude.com/claude-code) skills.
一个可分享的 Claude Code 技能（skill）小市场。

Currently it ships one skill:

## ✦ durable-product-playbook

**EN** — How one person (or a small team) plus an AI coding partner can grow an idea into a product
that stays **coherent, honest, and maintainable** across hundreds of sessions — instead of decaying
into a heap of contradictory one-off changes that no one, human or AI, can hold in their head.

An AI partner is brilliant per-session and amnesiac across sessions. Left alone, this produces
**drift**: the product slowly contradicts itself, re-litigates settled decisions, repeats failed
experiments, and quietly overpromises. This skill is the infrastructure that survives context loss.

**中文** — 一个人(或小团队)+ AI 编程搭档,如何把一个 idea 长成**连贯、诚实、可长期维护**的真产品,
而不是烂成一堆自相矛盾、谁都记不住的零碎改动。AI 搭档单次很强、跨会话健忘,放任不管就会**漂移**:
产品慢慢自相矛盾、反复推翻已定的决定、重做失败过的实验、不知不觉过度承诺。这个 skill 就是
**对抗"上下文丢失"的基础设施**。

### What's inside / 里面有什么

Six parts / 六个部分:

| Part | EN | 中文 |
|---|---|---|
| A | Collaboration infrastructure | 协作基础设施(工作手册/导航/记忆/命令) |
| B | Definition of Done + drift guards | 完成的纪律(DoD + 防漂移护栏) |
| C | Product discipline — honesty over hype | 产品纪律(先定边界·重构需求不破线·宁可交白卷·拿证据换声称·价值前置) |
| D | Execution patterns | 执行模式 |
| E | Design-system consistency | 设计体系一致性 |
| F | Working with the AI partner | 与 AI 协作元技巧 |

Plus three copy-paste reference templates / 外加三个 copy-paste 模板:
project manual (CLAUDE.md), Definition of Done + drift guards, deploy runbook.

It is fully generalized — domain examples (a market-observation tool) appear only as bracketed
illustrations. 完全通用,行业例子(盯盘类工具)只作括注示例。

---

## Install / 安装

### Option 1 — Marketplace (recommended) / 市场方式(推荐,一键装)

In Claude Code / 在 Claude Code 里:

```
/plugin marketplace add wuzefang/claude-skills
/plugin install durable-product-playbook@wuzefang-claude-skills
```

Then the skill triggers automatically when relevant, or invoke it explicitly.
之后 skill 会在相关场景自动触发,也可手动调用。

### Option 2 — Manual / 手动放置

Copy the skill folder into any project's skills directory:
把 skill 文件夹拷进任意项目的 skills 目录:

```
cp -r plugins/durable-product-playbook/skills/durable-product-playbook \
      <your-project>/.claude/skills/
```

---

## When it triggers / 何时触发

Use it when you're setting up project working agreements, writing a project manual / CLAUDE.md,
keeping docs and code in sync, worried an AI assistant keeps losing context between sessions,
defining what your product must refuse to do, tempted to overpromise, or want a deploy runbook or
design-system rules that survive context loss.

当你在定项目约定、写工作手册 / CLAUDE.md、让文档跟代码同步、担心 AI 跨会话丢上下文、给产品定
"绝不做什么"的边界、想过度承诺时刹车、或想要一份能扛住上下文丢失的部署 runbook / 设计体系规则时,
就用它。

It is about **durable practice, not one-off tasks** — it deliberately stays out of the way for a
single deploy script, summarizing a file, or a throwaway prototype.
它讲的是**长期实践,不是一次性活儿**——单条部署脚本、总结个文件、一次性原型,它会主动不掺和。

---

## License

MIT © wuzefang. See [LICENSE](LICENSE).
