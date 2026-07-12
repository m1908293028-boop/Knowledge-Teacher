# HTML 输出规范

当用户选择 HTML 输出时，最终回答必须是一个**完整、自包含的 HTML5 文档**，可直接在浏览器中打开并具有良好的排版。页面风格应与一本严谨的教科书相匹配：清晰、易读、适合打印。

## 1. 页面整体结构

- 使用 `<!DOCTYPE html>` 声明，语言设为 `zh-CN`。
- `<head>` 中必须包含以下内容：
  - 字符集 `<meta charset="UTF-8">`
  - 视口 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
  - 标题 `<title>知识点名称 - 知识教材</title>`
  - 内联 CSS 样式（见第4条），**不使用外部样式表**，以保证页面自包含。
  - 若包含数学公式，需引入 MathJax CDN：
    `<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>`
  - 若包含伪代码块，可选引入 Prism.js 高亮（无外部依赖亦可，使用 `<pre><code class="language-pseudo">` 即可）。
- `<body>` 内必须包含：
  - **面包屑导航**：`<nav class="breadcrumb">`，格式为 `📚 知识教材 > 当前知识点`，其中"知识教材"链接至 `index.html`（总目录页的占位链接，实际部署时指向总目录页面）。
  - **主内容区**：`<main><article>`，内部按教科书小节拆分，使用语义化标签（`<section>`、`<h2>~<h6>` 等）。
  - **前后导航（可选但推荐）**：`<footer class="prev-next">`，可暂时留空或填写占位文本（如"上一章""下一章"链接暂不生效，但保留结构，便于未来集成）。

## 2. 数学公式

- 行内公式使用 `\(...\)`，行间公式使用 `$$...$$`。
- 公式必须逐符号解释，不可仅堆砌。
- **重要**：HTML 中的花括号 `{` `}` 必须转义为 `&#123;` `&#125;`，尖括号 `<` `>` 必须转义为 `&lt;` `&gt;`。
- 详见 `references/html-math-syntax.md` 获取完整规范。
- 示例：
  ```html
  <p>权重更新的公式为：\(w_&#123;t+1&#125; = w_t - \eta \nabla L(w_t)\)</p>
  <p>其中 \(w_t\) 是当前权重，\(\eta\) 是学习率，\(\nabla L(w_t)\) 是损失函数关于权重的梯度。</p>
  
  <p>策略梯度定理：</p>
  $$
  \nabla_\theta J(\theta) = \mathbb{E}_&#123;\tau \sim \pi_\theta&#125; \left[ \sum_&#123;t=0&#125;^&#123;T&#125; \nabla_\theta \log \pi_\theta(a_t|s_t) A_t \right]
  $$
  ```

## 3. 伪代码

- 使用 `<pre><code class="language-pseudo">` 包裹伪代码。
- 伪代码之后，必须用自然语言逐段解释其逻辑。
- 示例：
  ```html
  <pre><code class="language-pseudo">
  function gradient_descent(f, start, lr, steps):
      x = start
      for i = 1 to steps:
          grad = compute_gradient(f, x)
          x = x - lr * grad
      return x
  </code></pre>
  <p>上述伪代码展示了梯度下降的核心循环：从初始点开始，每一步计算当前点的梯度，然后沿负梯度方向移动一小步，移动步长由学习率控制。</p>
  ```

## 4. 内联 CSS 样式（必须包含）

在 `<head>` 中添加 `<style>` 标签，设置基本课本风格。提供以下基准样式（可根据内容微调，但必须保持整体雅致）：

```css
body {
  font-family: "Georgia", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", serif;
  line-height: 1.8;
  max-width: 800px;
  margin: 0 auto;
  padding: 2em 1em;
  color: #333;
  background: #fff;
}
nav.breadcrumb {
  font-size: 0.9em;
  color: #666;
  margin-bottom: 2em;
}
nav.breadcrumb a {
  color: #666;
  text-decoration: none;
}
nav.breadcrumb a:hover {
  text-decoration: underline;
}
h1 { font-size: 2em; border-bottom: 2px solid #333; padding-bottom: 0.3em; }
h2 { font-size: 1.5em; margin-top: 2em; border-bottom: 1px solid #ccc; padding-bottom: 0.2em; }
h3 { font-size: 1.2em; margin-top: 1.5em; }
p { margin: 1em 0; text-align: justify; }
pre { background: #f5f5f5; padding: 1em; overflow-x: auto; border-left: 3px solid #333; }
code { font-family: "Courier New", monospace; font-size: 0.95em; }
blockquote { border-left: 3px solid #999; margin: 1em 0; padding: 0.5em 1em; color: #555; background: #f9f9f9; }
footer.prev-next { margin-top: 3em; padding-top: 1em; border-top: 1px solid #ccc; display: flex; justify-content: space-between; }
@media print { body { font-size: 12pt; } nav.breadcrumb, footer.prev-next { display: none; } }
```

## 5. 文件夹结构与命名约定

**目录结构**：
```
chapters/
├── index.html          # 首页（第2个HTML页面生成时自动创建）
├── backpropagation.html
├── rag-retrieval-rerank.html
└── ...
```

**文件命名规则**：
- 知识点英文名使用小写字母和连字符，如 `backpropagation.html`、`rag-retrieval-rerank.html`
- 首页固定为 `index.html`

**首页创建逻辑**：
- **第1个HTML页面**：只生成知识页，不创建首页
- **第2个及以后的HTML页面**：生成知识页 + 创建/更新首页
- 首页自动列出所有已存在的章节链接

**重要**：当用户选择HTML输出且这是第2个及以后的页面时，必须同时生成两个HTML：
1. 知识页面（如 `backpropagation.html`）
2. 首页（`index.html`），列出所有章节链接

**首页模板**（第2个页面生成时使用）：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>知识教材 - 目录</title>
    <style>
        /* 使用与知识页相同的CSS样式 */
    </style>
</head>
<body>
    <nav class="breadcrumb">📚 知识教材</nav>
    <main>
        <h1>知识教材目录</h1>
        <article>
            <!-- 动态生成章节列表 -->
            <section>
                <h2>已收录章节</h2>
                <ul>
                    <li><a href="backpropagation.html">反向传播算法</a></li>
                    <li><a href="rag-retrieval-rerank.html">RAG召回与重排</a></li>
                    <!-- 更多章节... -->
                </ul>
            </section>
        </article>
    </main>
</body>
</html>
```

**提示语**（每次生成HTML后附上）：
```
将此页面保存为 `知识点英文名.html`，并放入 `chapters/` 目录下。
（如果是第2个及以后的页面，请同时更新 `chapters/index.html` 首页）
```

**第2个及以后页面的输出要求**：
当这是第2个及以后的HTML页面时，必须在回答末尾同时提供首页HTML代码，格式如下：
```
---

## 首页更新

请将以下代码保存为 `chapters/index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
...
</html>
```
```

## 6. 与总导航页的配合

面包屑中的"知识教材"链接指向 `index.html`，该页面在第2个HTML页面生成时自动创建。首页会自动列出所有已收录的章节链接。

## 7. 参考文献与交叉引用

在每个知识页面的末尾（`</main>` 之前），必须包含参考文献部分：

```html
<section>
    <h2>参考文献</h2>
    <ol>
        <li>Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors. <em>Nature</em>, 323(6088), 533-536.</li>
        <li>Schulman, J., et al. (2017). Proximal policy optimization algorithms. <em>arXiv:1707.06347</em>.</li>
    </ol>
</section>
```

在正文中使用交叉引用：
```html
<p>根据 Rumelhart 等人 <sup>[1]</sup> 的原始论文，反向传播算法于 1986 年提出。</p>
```

## 8. 文档自检要求

写入文档后，**必须进行自检**，从以下角度审查文档质量：

1. **逻辑连贯性**：每一节是否自然引出下一节？是否存在逻辑跳跃？
2. **推导完整性**：从前提到结论是否每一步都有交代？是否有"显然可得""容易推导"等跳步？
3. **术语一致性**：同一概念是否使用了统一的术语和符号？是否有前后不一致？
4. **口吻适当性**：语气是否正式但不生硬？是否像课本而不是论文或博客？
5. **例子充分性**：每个抽象概念是否有具体例子支撑？例子是否足够简单明了？
6. **公式正确性**：数学公式是否语法正确、可渲染？推导过程是否有错误？
7. **前置依赖**：是否所有前置概念都已解释？读者是否能从头跟到尾？
8. **HTML规范性**：页面是否自包含？样式是否正确？导航是否完整？文件命名是否规范？

发现问题后，直接在文档中修正，无需向用户汇报检查过程。

## 9. 内容拆分

当触发拆分条件时，按以下规则生成多个 HTML 页面：

### 目录页结构

创建主文档作为目录页（如 `ppo-dpo-index.html`）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PPO与DPO - 知识教材</title>
    <!-- 同样的 CSS 样式 -->
</head>
<body>
    <nav class="breadcrumb">
        <a href="index.html">📚 知识教材</a> &gt; PPO与DPO
    </nav>
    <main>
        <article>
            <h1>PPO与DPO：从强化学习到直接偏好优化</h1>
            
            <section>
                <h2>概述</h2>
                <p>本章讲解两种主流的强化学习对齐算法：PPO（近端策略优化）和 DPO（直接偏好优化）。</p>
            </section>
            
            <section>
                <h2>章节列表</h2>
                <ul>
                    <li><a href="ppo.html">PPO：近端策略优化</a> - 策略梯度方法的稳定改进</li>
                    <li><a href="dpo.html">DPO：直接偏好优化</a> - 跳过奖励模型的直接优化</li>
                    <li><a href="ppo-dpo-comparison.html">PPO与DPO对比</a> - 两种方法的异同与选择</li>
                </ul>
            </section>
            
            <section>
                <h2>学习路径建议</h2>
                <p>建议按顺序学习：先理解 PPO 的基本原理，再学习 DPO 的创新思路，最后对比两者的优劣。</p>
            </section>
        </article>
    </main>
</body>
</html>
```

### 子页面结构

每个子概念创建独立页面（如 `ppo.html`），保持完整的页面结构：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <!-- 同样的 head 内容 -->
</head>
<body>
    <nav class="breadcrumb">
        <a href="index.html">📚 知识教材</a> &gt; 
        <a href="ppo-dpo-index.html">PPO与DPO</a> &gt; 
        PPO
    </nav>
    <main>
        <article>
            <h1>PPO：近端策略优化</h1>
            <!-- 完整的讲解内容 -->
        </article>
    </main>
    <footer class="prev-next">
        <span>上一章：<a href="ppo-dpo-index.html">目录</a></span>
        <span>下一章：<a href="dpo.html">DPO</a></span>
    </footer>
</body>
</html>
```

### 首页更新

每次生成新的 HTML 页面后，必须更新 `index.html`，在"已收录章节"中添加目录页链接（不是子页面链接）。
