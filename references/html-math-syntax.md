# HTML 数学公式渲染规范

本文件说明如何在 HTML 文档中正确书写数学公式，确保 MathJax 能正常渲染。

## 核心原则

HTML 中的数学公式必须使用 **MathJax 语法**，不是 LaTeX 语法。虽然两者相似，但有关键区别。

## 1. MathJax 配置

HTML 文件的 `<head>` 中必须包含 MathJax 脚本：

```html
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
```

## 2. 行内公式

**正确写法**：使用 `\(...\)` 包裹

```html
<p>权重更新公式为 \(w_{t+1} = w_t - \eta \nabla L(w_t)\)，其中 \(\eta\) 是学习率。</p>
```

**错误写法**：
```html
<!-- 错误：使用 $...$ -->
<p>权重更新公式为 $w_{t+1} = w_t - \eta \nabla L(w_t)$</p>

<!-- 错误：使用 $$...$$ 作为行内公式 -->
<p>权重更新公式为 $$w_{t+1} = w_t - \eta \nabla L(w_t)$$</p>
```

## 3. 行间公式（独立成行）

**正确写法**：使用 `$$...$$` 包裹，公式单独成行

```html
<p>策略梯度定理：</p>
$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
$$
```

**错误写法**：
```html
<!-- 错误：公式与文字在同一行 -->
<p>策略梯度定理：$$\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]$$</p>

<!-- 错误：使用 \[...\] -->
<p>策略梯度定理：</p>
\[
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
\]
```

## 4. 常用数学符号

| 符号 | 代码 | 示例 |
|------|------|------|
| 下标 | `_{}` | \(x_{t+1}\) |
| 上标 | `^{}` | \(x^{2}\) |
| 分数 | `\frac{}{}` | \(\frac{a}{b}\) |
| 求和 | `\sum_{i=1}^{n}` | \(\sum_{i=1}^{n} x_i\) |
| 积分 | `\int_{a}^{b}` | \(\int_{0}^{1} f(x) dx\) |
| 期望 | `\mathbb{E}` | \(\mathbb{E}[X]\) |
| 梯度 | `\nabla` | \(\nabla_\theta\) |
| 偏导 | `\frac{\partial}{\partial}` | \(\frac{\partial L}{\partial w}\) |
| 向量 | `\mathbf{x}` | \(\mathbf{x}\) |
| 矩阵 | `\mathbf{W}` | \(\mathbf{W}\) |
| 转置 | `^{T}` | \(\mathbf{x}^{T}\) |
| 点积 | `\cdot` | \(\mathbf{w} \cdot \mathbf{x}\) |
| 元素乘 | `\odot` | \(\mathbf{a} \odot \mathbf{b}\) |
| sigmoid | `\sigma` | \(\sigma(z)\) |
| softmax | `\text{softmax}` | \(\text{softmax}(z)\) |
| KL散度 | `D_{KL}` | \(D_{KL}(P \| Q)\) |
| 范数 | `\|...\|` | \(\|\mathbf{x}\|\) |
| 对数 | `\log` | \(\log x\) |
| 指数 | `\exp` | \(\exp(x)\) |
| 正比 | `\propto` | \(y \propto x\) |
| 大O | `\mathcal{O}` | \(\mathcal{O}(n^2)\) |

## 5. 常见错误与修复

### 错误1：花括号未转义

HTML 中 `{` 和 `}` 是特殊字符，需要转义为 `&#123;` 和 `&#125;`。

**错误**：
```html
\(x_{t+1}\)
```

**正确**：
```html
\(x_&#123;t+1&#125;\)
```

### 错误2：百分号未转义

HTML 中 `%` 需要转义为 `%25` 或使用 `&#37;`。

**错误**：
```html
\(100\%\)
```

**正确**：
```html
\(100\&#37;\)
```

### 错误3：尖括号未转义

HTML 中 `<` 和 `>` 需要转义为 `&lt;` 和 `&gt;`。

**错误**：
```html
\(x < y\)
```

**正确**：
```html
\(x &lt; y\)
```

### 错误4：公式与文字混排

行间公式必须单独成行，不能与文字在同一行。

**错误**：
```html
<p>公式为 $$E=mc^2$$ 是爱因斯坦的质能方程。</p>
```

**正确**：
```html
<p>爱因斯坦的质能方程：</p>
$$
E=mc^2
$$
```

### 错误5：公式中包含HTML标签

公式中不能包含 HTML 标签，所有内容都必须是纯文本。

**错误**：
```html
$$\textbf{x} = \mathbf{W}\mathbf{h}$$
```

**正确**：
$$
\mathbf{x} = \mathbf{W}\mathbf{h}
$$

## 6. 完整示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>数学公式示例</title>
    <script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
</head>
<body>
    <h1>数学公式渲染示例</h1>
    
    <h2>行内公式</h2>
    <p>权重更新公式：\(w_&#123;t+1&#125; = w_t - \eta \nabla L(w_t)\)</p>
    <p>其中 \(\eta\) 是学习率，\(\nabla L(w_t)\) 是损失函数的梯度。</p>
    
    <h2>行间公式</h2>
    <p>策略梯度定理：</p>
    $$
    \nabla_\theta J(\theta) = \mathbb{E}_&#123;\tau \sim \pi_\theta&#125; \left[ \sum_&#123;t=0&#125;^&#123;T&#125; \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
    $$
    
    <p>KL散度定义：</p>
    $$
    D_&#123;KL&#125;(P \| Q) = \sum_x P(x) \log \frac&#123;P(x)&#125;&#123;Q(x)&#125;
    $$
</body>
</html>
```

## 7. 检查清单

写完 HTML 文件后，检查以下项：

- [ ] `<head>` 中包含 MathJax 脚本
- [ ] 行内公式使用 `\(...\)` 包裹
- [ ] 行间公式使用 `$$...$$` 包裹
- [ ] 行间公式单独成行，不与文字混排
- [ ] 花括号 `{` `}` 已转义为 `&#123;` `&#125;`
- [ ] 尖括号 `<` `>` 已转义为 `&lt;` `&gt;`
- [ ] 百分号 `%` 已转义为 `&#37;`
- [ ] 公式中不包含 HTML 标签
- [ ] 在浏览器中打开文件，验证公式正确渲染

## 8. 调试技巧

如果公式没有正确渲染：

1. **打开浏览器控制台**（F12），查看是否有错误信息
2. **检查 MathJax 是否加载**：在控制台输入 `MathJax`，如果没有报错说明已加载
3. **检查公式语法**：在 MathJax 官网测试公式
4. **检查特殊字符**：确保所有 HTML 特殊字符已正确转义
