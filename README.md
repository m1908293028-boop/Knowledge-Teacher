# Knowledge Teacher - Agent Skill

[![skills.sh](https://skills.sh/b/m1908293028-boop/Knowledge-Teacher)](https://skills.sh/m1908293028-boop/Knowledge-Teacher)

一个用于系统性讲授知识点的 Agent Skill，能够根据用户的基础水平自适应调整讲解深度，生成高质量的教学文档。

## 功能特点

- **自适应背景检测**：自动询问用户的专业背景和知识水平，根据回答调整讲解深度
- **前置概念确认**：识别并确认用户对关键前置概念的了解程度
- **系统性讲解**：从直觉引入到原理推导，完整覆盖知识脉络
- **数学公式支持**：使用 Markdown 格式呈现数学公式和推导
- **多维度示例**：生活类比、简化学术例子、真实应用场景
- **互联网搜索与参考文献**：撰写前自动搜索权威来源，生成学术格式的参考文献列表
- **交叉引用**：正文中引用来源（如 [1]），增强内容可信度
- **网络异常处理**：搜索失败时询问用户选择（VPN重试/切换来源/用户指定来源/直接输出等）
- **探索性学习路径**：每个知识点结尾提供进阶研究方向（直接延伸、横向拓展、理论深挖、实践项目、开放问题）
- **质量自检**：自动审查文档的逻辑性、完整性和一致性

## 安装方法

### 方式一：直接复制

将 `knowledge-teacher` 文件夹复制到你的项目目录下的 `.opencode/skills/` 中。

### 方式二：Git 克隆

```bash
cd your-project
git clone https://github.com/m1908293028-boop/Knowledge-Teacher.git .opencode/skills/knowledge-teacher
```

## 使用方法

在 OpenCode 中，当用户询问某个概念的定义、原理、推导时，该 skill 会自动触发。例如：

- "给我讲一下反向传播算法"
- "解释什么是注意力机制"
- "Transformer 的原理是什么"
- "DPO 和 PPO 的区别是什么"

Skill 会自动：
1. 询问用户的基础背景（零基础/有自学基础/科班出身）
2. 根据背景进行二次确认（确认前置概念或深入问题）
3. 搜索互联网获取参考资料
4. 生成完整的教学文档（Markdown 或 HTML 格式）
5. 进行质量自检
6. 提供探索性学习路径

## 文件结构

```
knowledge-teacher/
├── SKILL.md                              # Skill 主文件
├── README.md                             # 本文件
├── LICENSE                               # MIT 许可证
├── .gitignore                            # Git 忽略配置
├── CHANGELOG.md                          # 版本记录
└── references/
    ├── math-syntax.md                    # 数学公式语法指南
    ├── output-format-html.md             # HTML 输出规范
    ├── output-format-markdown.md         # Markdown 输出规范
    ├── network-error-handling.md         # 网络异常处理流程
    └── examples/
        ├── html/
        │   ├── index.html                # 首页示例
        │   ├── docker.html               # Docker 示例
        │   ├── linux.html                # Linux 示例
        │   ├── multi-token-prediction.html # MTP 示例
        │   └── rag-retrieval-rerank.html  # RAG 示例
        └── markdown/
            ├── backpropagation.md        # 反向传播示例
            ├── ppo-dpo-evolution.md      # PPO/DPO 演进示例
            └── rag-recall-rerank.md      # RAG 检索技术示例
```

## 输出格式

Skill 支持两种输出格式：

### Markdown 文档
- 文件名以知识点命名（如 `反向传播.md`）
- 包含完整的数学公式、推导、示例
- 末尾包含参考文献列表

### HTML 页面
- 自包含的 HTML5 文档，可直接在浏览器打开
- 精美的课本风格排版
- 自动生成首页（index.html），列出所有章节
- 支持 MathJax 渲染数学公式

## 自定义

你可以通过修改 `SKILL.md` 来调整：
- 讲解的深度和风格
- 询问用户的问题
- 文档的输出格式
- 质量检查的标准

## 示例输出

查看 `references/examples/` 目录下的示例文档，了解 skill 生成的教学内容质量：

**Markdown 格式示例**（`references/examples/markdown/`）：
- **backpropagation.md**：神经网络反向传播算法
- **ppo-dpo-evolution.md**：强化学习对齐算法演进（含完整推导）
- **rag-recall-rerank.md**：RAG 检索增强生成技术

**HTML 格式示例**（`references/examples/html/`）：
- **index.html**：首页示例
- **docker.html**：Docker 容器化技术
- **linux.html**：Linux 操作系统
- **multi-token-prediction.html**：大模型推理加速
- **rag-retrieval-rerank.html**：RAG 召回与重排

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 贡献

欢迎提交 Issue 和 Pull Request！

## 作者

Created with OpenCode Knowledge Teacher Skill
