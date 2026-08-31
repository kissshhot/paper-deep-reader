# Paper Deep Reader

面向 Codex 的论文深度阅读 Skill。它不仅总结论文，还会拆解研究动机、方法和实验，并使用具体数值把核心方法完整推演一遍。

## 功能

- 详细解释论文的 **Motivation、Method 和 Results**
- 梳理输入、输出、关键模块、训练目标以及训练与推理流程
- 使用具体样本演示方法从输入到输出的完整过程
- 遇到数学公式时，为变量赋予合法数值并逐步计算中间结果
- 提炼论文最具创新性的贡献，并说明它与已有方法的差异
- 区分作者承认的局限与独立分析，给出可验证的改进方向
- 尽量标注章节、公式、算法、图表等证据位置，避免只依赖摘要

## 安装

### 使用 Skill Installer

在 Codex 中调用：

```text
$skill-installer https://github.com/kissshhot/paper-deep-reader
```

### 手动安装

将仓库克隆到个人 Skill 目录：

```bash
git clone https://github.com/kissshhot/paper-deep-reader.git "$HOME/.agents/skills/paper-deep-reader"
```

Codex 通常会自动检测新安装的 Skill；如果没有出现，请重新启动 Codex。

更多信息参见 [OpenAI Skills 官方文档](https://developers.openai.com/codex/skills)。

## 使用方法

向 Codex 提供论文 PDF、网页链接、论文标题或正文，然后明确调用：

```text
使用 $paper-deep-reader 深入解读这篇论文，并给出带具体数值的完整方法示例。
```

也可以提出更具体的要求：

```text
使用 $paper-deep-reader 阅读这篇论文。重点解释核心损失函数，
用一个二维教学示例代入数值推导，并分析该方法在小样本场景中的不足。
```

## 输出结构

Skill 默认按照以下顺序组织论文解读：

1. 一句话结论与论文全景
2. Motivation：问题为何值得研究
3. Method：方法如何工作
4. 具体数值例子：从输入到输出完整推演
5. Results：实验结果说明了什么
6. 最具创新性的点
7. 不足与可能的改进
8. 读者应记住的要点

## 数值推演原则

当论文方法包含数学公式时，Skill 会：

1. 定义变量、张量形状、单位或取值范围
2. 优先使用论文中的示例；否则明确标注为“教学用简化示例”
3. 将具体数值逐项代入关键公式
4. 展示中间计算结果和最终输出
5. 说明简化示例与真实模型之间的对应关系
6. 检查维度、归一化、概率范围和算术一致性

如果方法没有公式，则会用具体样本逐步展示每个模块如何改变输入、状态或决策。

## 文件结构

```text
paper-deep-reader/
├── SKILL.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：论文阅读工作流、证据边界和输出规范
- `agents/openai.yaml`：Skill 的显示名称、简介和默认调用提示

## 适用范围

适合机器学习、人工智能、计算机科学及其他包含明确研究方法和实验流程的论文。对于只能取得摘要或正文不完整的论文，Skill 会明确说明材料边界，不会虚构缺失的方法或实验细节。
