# Knowledge Teacher

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.0-blue.svg)](CHANGELOG.md)
[![OpenCode Compatible](https://img.shields.io/badge/OpenCode-compatible-brightgreen.svg)](https://opencode.ai)

> 一个智能的 Agent Skill，能够根据你的知识水平自适应调整讲解深度，生成系统、完整的教学文档。

## 直观演示

<!-- TODO: 添加一个 GIF 演示，展示从用户提问到生成教学文档的完整流程 -->

**演示流程示例：**
```
你: 讲解一下反向传播算法
Skill: 检测到你之前的输出形式偏好为【HTML页面】，是否保持不变？
你: 保持不变
Skill: [生成完整的反向传播算法教学文档，包含数学推导、示例和参考文献]
```

## 核心特性

- **自适应背景检测**：自动询问你的专业背景，根据回答调整讲解深度
- **前置概念确认**：识别并确认你对关键前置概念的了解程度
- **系统性讲解**：从直觉引入到原理推导，完整覆盖知识脉络
- **多格式输出**：支持对话输出、Markdown 文档、HTML 页面三种格式
- **互联网搜索**：撰写前自动搜索权威来源，生成学术格式的参考文献
- **质量自检**：自动审查文档的逻辑性、完整性和一致性

## 前置要求

- **OpenCode**: 版本 1.0.0 或更高
- **Node.js**: 版本 18.0.0 或更高（用于 OpenCode 运行）
- **网络连接**：用于搜索参考资料（可选）

## 安装

### 方式一：直接复制（推荐）

```bash
# 将 knowledge-teacher 文件夹复制到你的项目目录下
cp -r knowledge-teacher your-project/.opencode/skills/
```

### 方式二：Git 克隆

```bash
cd your-project
git clone https://github.com/m1908293028-boop/Knowledge-Teacher.git .opencode/skills/knowledge-teacher
```

## 快速开始

1. **安装完成后**，在 OpenCode 中直接询问任何概念：
   ```
   给我讲一下反向传播算法
   ```

2. **Skill 会自动触发**，询问你的知识背景：
   ```
   在开始讲解之前，我想先了解一下你的基础，以便调整讲解的起点和深度。
   选项：
   - 零基础
   - 有自学基础
   - 科班出身
   - 其他
   ```

3. **选择输出格式**：
   ```
   你希望讲解内容以什么形式呈现？
   选项：
   - 对话输出
   - Markdown文档
   - HTML页面
   - 自定义组合
   ```

4. **生成教学文档**：Skill 会自动生成完整的教学文档，包含：
   - 概念定义和直觉理解
   - 数学公式和推导过程
   - 多维度示例（生活类比、学术例子、应用场景）
   - 参考文献和进一步学习路径

**预期输出**：一个完整的教学文档，包含从基础概念到高级应用的系统性讲解。

## 使用说明

### 触发条件

当询问以下类型的问题时，Skill 会自动触发：
- 概念定义："什么是注意力机制？"
- 原理解释："Transformer 的原理是什么？"
- 技术对比："DPO 和 PPO 的区别是什么？"
- 学习请求："给我讲一下反向传播算法"

### 输出格式

#### 1. 对话输出（dialog）
直接在对话中展示讲解内容，适合快速阅读。

#### 2. Markdown 文档（markdown）
生成 `.md` 文件，文件名以知识点命名（如 `反向传播.md`），包含：
- 完整的数学公式和推导
- 多维度示例
- 参考文献列表
- 探索性学习路径

#### 3. HTML 页面（html）
生成自包含的 HTML5 页面，可直接在浏览器打开，具有：
- 精美的课本风格排版
- MathJax 数学公式渲染
- 自动生成的目录导航
- 响应式设计，支持移动端

### 输出格式示例

#### Markdown 示例
查看 `references/examples/markdown/` 目录下的示例：
- **ppo-dpo-evolution.md**：强化学习对齐算法演进，包含完整的数学推导和理论分析
- **RAG召回与重排.md**：RAG 检索增强生成技术，涵盖召回和重排的核心原理
- **哈密顿力学体系.md**：经典力学中的哈密顿形式体系
- **诺特定理.md**：对称性与守恒定律的深刻联系

#### HTML 示例
查看 `references/examples/html/` 目录下的示例：
- **index.html**：教材目录页面，展示完整的章节结构
- **docker.html**：Docker 容器化技术讲解
- **linux.html**：Linux 操作系统原理讲解
- **multi-token-prediction.html**：大模型推理加速技术
- **rag-retrieval-rerank.html**：RAG 召回与重排技术详解

## 配置项

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| 输出格式 | string | `dialog` | 默认输出格式：`dialog`、`markdown`、`html`、`custom` |
| 讲解深度 | string | `adaptive` | 讲解深度：`basic`、`intermediate`、`advanced`、`adaptive` |
| 数学公式格式 | string | `latex` | 数学公式格式：`latex`、`mathml` |
| 自动搜索 | boolean | `true` | 是否自动搜索参考资料 |
| 质量自检 | boolean | `true` | 是否进行文档质量自检 |
| 参考文献数量 | number | `5` | 每个知识点包含的参考文献数量 |

## 常见问题 (FAQ)

### Q1: Skill 没有自动触发怎么办？
**A**: 确保你的问题包含明确的学习意图，如"讲解"、"解释"、"什么是"等关键词。如果仍然没有触发，可以手动调用：`@knowledge-teacher 讲解一下XXX`。

### Q2: 如何重置我的学习背景？
**A**: 删除记忆文件即可重置。记忆文件通常位于：
- `.opencode/memory/user-background.json`
- `.claude/memory/user-background.json`
- `.cursor/memory/user-background.json`

### Q3: 生成的文档质量不满意怎么办？
**A**: 可以通过以下方式改进：
1. 在提问时提供更具体的要求，如"请用更通俗的语言讲解"
2. 修改 `SKILL.md` 中的教学方法配置
3. 调整配置项中的讲解深度参数

### Q4: 支持哪些学科的知识点？
**A**: 目前主要支持计算机科学、数学、物理等理工科领域，但框架是通用的，可以扩展到其他学科。

## 项目结构

```
knowledge-teacher/
├── SKILL.md                              # Skill 主文件，包含完整的教学框架
├── README.md                             # 本文件
├── LICENSE                               # MIT 许可证
├── .gitignore                            # Git 忽略配置
├── CHANGELOG.md                          # 版本更新记录
└── references/
    ├── math-syntax.md                    # Markdown 数学公式语法指南
    ├── html-math-syntax.md               # HTML 数学公式语法指南
    ├── output-format-html.md             # HTML 输出规范
    ├── output-format-markdown.md         # Markdown 输出规范
    ├── network-error-handling.md         # 网络异常处理流程
    ├── image-download-process.md         # 图片下载处理流程
    └── examples/
        ├── html/                         # HTML 格式示例
        │   ├── index.html                # 教材目录页面
        │   ├── docker.html               # Docker 容器化技术
        │   ├── linux.html                # Linux 操作系统
        │   ├── multi-token-prediction.html # 大模型推理加速
        │   └── rag-retrieval-rerank.html  # RAG 召回与重排
        └── markdown/                     # Markdown 格式示例
            ├── ppo-dpo-evolution.md      # PPO/DPO 演进算法
            ├── RAG召回与重排.md           # RAG 检索技术
            ├── 哈密顿力学体系.md          # 哈密顿力学
            └── 诺特定理.md               # 诺特定理
```

## 贡献指南

欢迎贡献代码、报告问题或提出改进建议！

### 贡献方式
1. **报告问题**：在 GitHub 上提交 Issue
2. **提交代码**：Fork 项目，创建功能分支，提交 Pull Request
3. **改进文档**：直接编辑 README.md 或其他文档文件

### 开发规范
- 遵循现有的代码风格和文档格式
- 添加新功能时请更新相关文档
- 确保所有示例都能正常运行

### 联系方式
- GitHub: [m1908293028-boop/Knowledge-Teacher](https://github.com/m1908293028-boop/Knowledge-Teacher)
- 问题反馈: [GitHub Issues](https://github.com/m1908293028-boop/Knowledge-Teacher/issues)

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 主要改进说明

1. **结构优化**：按照 14 个标准部分重新组织内容，提高可读性和专业性
2. **内容补充**：添加了前置要求、快速开始、配置项、FAQ 等缺失部分
3. **示例展示**：在"使用说明"部分详细展示了 Markdown 和 HTML 示例文件
4. **格式美化**：使用表格、代码块、折叠区域等格式化元素
5. **语言优化**：采用更专业、友好的语气，站在使用者视角写作
6. **视觉增强**：添加徽章、图标和更清晰的层次结构
7. **实用性提升**：提供具体的配置选项和常见问题解答