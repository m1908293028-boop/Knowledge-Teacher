# Markdown 输出规范

当用户选择 Markdown 文档输出时，遵循以下规范：

## 文件命名规则

- 使用知识点的中文名称或英文名称命名文件
- 文件扩展名为 `.md`
- 示例：`反向传播.md`、`rag-retrieval-rerank.md`

## 文档结构

```markdown
# 知识点名称

## 一、概述

简要介绍本知识点的核心内容和应用场景。

## 二、前置概念

列出理解本知识点所需的基础概念。

## 三、核心内容

详细讲解知识点的原理、机制和推导过程。

### 3.1 子主题一

具体内容...

### 3.2 子主题二

具体内容...

## 四、示例

提供生活类比、简化学术例子和真实应用片段。

## 五、总结

概括知识点的本质，给出学习路径建议。

## 六、常见问题

列出常见误解和学习检查清单。
```

## 数学公式规范

- 行内公式使用 `$...$`，如 `$E=mc^2$`
- 行间公式使用 `$$...$$`，如：
  ```
  $$w_{t+1} = w_t - \eta \nabla L(w_t)$$
  ```
- 公式必须逐符号解释，不可仅堆砌

## 伪代码规范

使用代码块包裹伪代码，语言标记为 `pseudo`：

```pseudo
function gradient_descent(f, start, lr, steps):
    x = start
    for i = 1 to steps:
        grad = compute_gradient(f, x)
        x = x - lr * grad
    return x
```

伪代码之后，必须用自然语言逐段解释其逻辑。

## 文档自检要求

写入文档后，**必须进行自检**，从以下角度审查文档质量：

1. **逻辑连贯性**：每一节是否自然引出下一节？是否存在逻辑跳跃？
2. **推导完整性**：从前提到结论是否每一步都有交代？是否有"显然可得""容易推导"等跳步？
3. **术语一致性**：同一概念是否使用了统一的术语和符号？是否有前后不一致？
4. **口吻适当性**：语气是否正式但不生硬？是否像课本而不是论文或博客？
5. **例子充分性**：每个抽象概念是否有具体例子支撑？例子是否足够简单明了？
6. **公式正确性**：数学公式是否语法正确、可渲染？推导过程是否有错误？
7. **前置依赖**：是否所有前置概念都已解释？读者是否能从头跟到尾？
8. **参考文献**：是否所有引用都标注了来源？参考文献格式是否规范？

发现问题后，直接在文档中修正，无需向用户汇报检查过程。

## 参考文献与交叉引用

在每个文档的末尾，必须包含参考文献部分：

```markdown
## 参考文献

1. Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*, 323(6088), 533-536.
2. Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). Proximal policy optimization algorithms. *arXiv preprint arXiv:1707.06347*.
3. Rafailov, R., Sharma, A., Mitchell, E., Ermon, S., Manning, C. D., & Finn, C. (2023). Direct preference optimization: Your language model is secretly a reward model. *NeurIPS 2023*.
```

在正文中使用交叉引用：
```markdown
根据 Rumelhart 等人 [1] 的原始论文，反向传播算法于 1986 年提出。
```

参考文献要求：
- 优先选择原始论文、权威教科书、官方文档
- 包含作者、年份、标题、出处
- 按引用顺序编号
- 在正文中用 `[1]`、`[2]` 等标记引用位置

## 内容拆分

当触发拆分条件时，按以下规则生成多个 Markdown 文档：

### 目录页结构

创建主文档作为目录页（如 `ppo-dpo-index.md`）：

```markdown
# PPO与DPO：从强化学习到直接偏好优化

## 概述

本章讲解两种主流的强化学习对齐算法：PPO（近端策略优化）和 DPO（直接偏好优化）。

## 章节列表

- [PPO：近端策略优化](ppo.md) - 策略梯度方法的稳定改进
- [DPO：直接偏好优化](dpo.md) - 跳过奖励模型的直接优化
- [PPO与DPO对比](ppo-dpo-comparison.md) - 两种方法的异同与选择

## 学习路径建议

建议按顺序学习：先理解 PPO 的基本原理，再学习 DPO 的创新思路，最后对比两者的优劣。
```

### 子页面结构

每个子概念创建独立页面（如 `ppo.md`），保持完整的文档结构：

```markdown
# PPO：近端策略优化

[返回目录](ppo-dpo-index.md) | [下一章：DPO](dpo.md)

## 一、概述

PPO（Proximal Policy Optimization）是一种...

## 二、核心内容

...

## 参考文献

1. Schulman, J., et al. (2017). Proximal policy optimization algorithms. *arXiv:1707.06347*.

---

[返回目录](ppo-dpo-index.md) | [下一章：DPO](dpo.md)
```

### 文件组织

拆分后的文件应放在同一目录下：

```
output/
├── ppo-dpo-index.md      # 目录页
├── ppo.md                 # PPO 详解
├── dpo.md                 # DPO 详解
├── ppo-dpo-comparison.md  # 对比分析
└── images/                # 图片目录
    └── ppo-architecture.png
```
