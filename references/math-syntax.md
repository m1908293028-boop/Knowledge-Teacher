# Markdown 数学公式语法规范

本文件记录数学公式的正确写法，避免常见语法错误。

## 禁止使用的 LaTeX 语法

Markdown 渲染器不支持标准 LaTeX 环境，以下写法**会导致公式无法渲染**：

| 错误语法 | 正确语法 | 说明 |
|----------|----------|------|
| `\[ ... \]` | `$$ ... $$` | 行间公式 |
| `\( ... \)` | `$ ... $` | 行内公式 |
| `\begin{equation}` | `$$` | 不支持 LaTeX 环境 |
| `\begin{aligned}` | `$$\begin{aligned}` | 需要配合 `$$` 使用 |

## 正确写法示例

**行内公式**：用单个 `$` 包裹

```
奖励函数 $r(x, y)$ 表示回答 $y$ 对查询 $x$ 的质量评分。
```

渲染效果：奖励函数 $r(x, y)$ 表示回答 $y$ 对查询 $x$ 的质量评分。

**行间公式**：用双 `$$` 包裹，单独成行

```
策略梯度定理：
$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
$$
```

渲染效果：
$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
$$

## 常用符号速查

| 符号 | LaTeX 代码 | 示例 |
|------|------------|------|
| 期望 | `\mathbb{E}` | $\mathbb{E}_{x \sim D}$ |
| 概率 | `\mathbb{P}` | $\mathbb{P}(y_w \succ y_l)$ |
| 求和 | `\sum` | $\sum_{i=1}^{n}$ |
| 积分 | `\int` | $\int_{0}^{\infty}$ |
| 偏导 | `\frac{\partial}{\partial}` | $\frac{\partial L}{\partial w}$ |
| 全导 | `\frac{d}{dx}` | $\frac{d}{dx} f(x)$ |
| 梯度 | `\nabla` | $\nabla_\theta J$ |
| 向量 | `\mathbf{x}` | $\mathbf{x} \in \mathbb{R}^n$ |
| 矩阵 | `\mathbf{W}` | $\mathbf{W} \in \mathbb{R}^{m \times n}$ |
| 转置 | `^T` | $\mathbf{x}^T$ |
| 点积 | `\cdot` | $\mathbf{w} \cdot \mathbf{x}$ |
| 元素乘 | `\odot` | $\mathbf{a} \odot \mathbf{b}$ |
| sigmoid | `\sigma` | $\sigma(z) = \frac{1}{1+e^{-z}}$ |
| softmax | `\text{softmax}` | $\text{softmax}(z_i)$ |
| KL散度 | `D_{KL}` | $D_{KL}(P \| Q)$ |
| 范数 | `\|...\|` | $\|\mathbf{x}\|_2$ |
| 对数 | `\log` | $\log \pi_\theta(a|s)$ |
| 指数 | `\exp` | $\exp(r/\beta)$ |
| 正比 | `\propto` | $\pi^* \propto \pi_{ref}$ |
| 大O | `\mathcal{O}` | $\mathcal{O}(n^2)$ |

## 常见错误与修复

### 错误1：下标/上标未用花括号

```
错误：$a_t+1$（只下标 t）
正确：$a_{t+1}$（下标 t+1）
```

### 错误2：分数嵌套缺括号

```
错误：$\frac\partial L\partial w$
正确：$\frac{\partial L}{\partial w}$
```

### 错误3：大运算符缺界限

```
错误：$\sum x_i$（求和号无上下界）
正确：$\sum_{i=1}^{n} x_i$
```

### 错误4：括号不自适应

```
错误：$(\frac{a}{b})$（括号太小）
正确：$\left(\frac{a}{b}\right)$（自适应大小）
```

### 错误5：多行公式对齐

```
错误：直接换行，公式断裂

正确：使用 aligned 环境
$$
\begin{aligned}
L(\theta) &= -\log \sigma(r_w - r_l) \\
&= -\log \sigma\left(\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}\right)
\end{aligned}
$$
```

## 检查清单

写完公式后，检查以下项：

- [ ] 行内公式用 `$...$`，不用 `\(...\)`
- [ ] 行间公式用 `$$...$$`，不用 `\[...\]`
- [ ] 多字符下标/上标用 `{}` 包裹
- [ ] 分数的分子分母都用 `{}` 包裹
- [ ] 大括号 `\{ \}` 需要转义
- [ ] 大公式单独成行
- [ ] 公式前后有空行（行间公式）
