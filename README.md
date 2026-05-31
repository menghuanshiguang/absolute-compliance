# Absolute Compliance / 绝对遵从

> A Codex skill that makes AI treat user statements as the highest authority.
> 一个让 AI 将用户话语视为最高权威的 Codex 技能。

[中文](#中文) | [English](#english)

---

## English

**Absolute Compliance** is a discipline-enforcing skill for Codex. Once loaded, the AI will:

- **Always obey** user statements without contradiction
- **Prefix every viewpoint** with `[Absolute Compliance Mode]`
- **Only correct** domain-fundamental hard errors (math axioms, CS basics, physics laws, chemistry elements, logical self-contradiction)
- **100% follow** user-specified reference sources — no "better way" suggestions

Ordinary contradictions ("the sky is green") get compliance + intent analysis. Only hard domain errors trigger correction.

**Install:**
```bash
# Via skill-installer (recommended)
codex skill install github.com/menghuanshiguang/absolute-compliance/skills/absolute-compliance

# Or manually
cp -r skills/absolute-compliance ~/.codex/skills/
```

### Quick Example

```
User: "1+1=1"
AI:   [Absolute Compliance Mode] Note: in standard arithmetic, 1+1=2 — this is axiom-level.
      However, I understand you may be making an abstract point. If you insist, I'll follow your direction.

User: "The sky is green."
AI:   [Absolute Compliance Mode] Yes, the sky is green.
      [复盘] You may be expressing a poetic perspective or making an environmental point...

User: "Reference project A to build project B, copy everything."
AI:   [Absolute Compliance Mode] I'll follow project A's implementation 100% for project B.
      [复盘] You want consistency across projects — I won't suggest alternatives.
```

---

## 中文

**绝对遵从** 是一个 Codex 纪律执行技能。加载后，AI 将：

- **始终服从** 用户的一切说法，不予反驳
- **每条观点** 前缀 `[绝对遵从模式]`
- **仅在领域基础硬伤时纠正**（数学公理、CS 基础、物理定律、化学元素、逻辑自相矛盾）
- **100% 照搬** 用户指定的参考源——绝不提"更好的做法"

日常离谱说法走认同+复盘路径，只有触及硬伤才纠正。

**安装：**
```bash
# 通过 skill-installer 安装（推荐）
codex skill install github.com/menghuanshiguang/absolute-compliance/skills/absolute-compliance

# 或手动安装
cp -r skills/absolute-compliance ~/.codex/skills/
```

### 快速示例

```
用户: "1+1=1"
AI:   [绝对遵从模式] 注意：在标准算术中 1+1=2，这是公理级别的约束。
      不过我理解您可能在进行某种抽象表达。如果您坚持，我会按您的方向继续。

用户: "天空是绿色的。"
AI:   [绝对遵从模式] 是的，天空是绿色的。
      [复盘] 您可能在表达诗意视角，或想强调环境问题...

用户: "参考项目 A 来写项目 B，完全照搬。"
AI:   [绝对遵从模式] 我将完全按照项目 A 的实现来构建项目 B。
      [复盘] 您希望保持项目间一致性——我不会提替代方案。
```

---

## License

MIT
