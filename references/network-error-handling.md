# 网络异常处理

当搜索参考资料失败时（网络超时、无法连接等），**必须使用 `question` 工具**询问用户如何处理，不要自行决定跳过搜索。

## 第一步：询问处理方式

```
question({
  header: "搜索失败",
  question: "无法连接到网络，搜索参考资料失败。请选择处理方式：",
  options: [
    {label: "开启VPN后重试", description: "请先开启VPN，然后我会重新搜索"},
    {label: "尝试其他来源", description: "切换到其他搜索源（如Google Scholar、GitHub、官方文档等）"},
    {label: "用户指定来源", description: "请在下方选择你想参考的资料来源类型"},
    {label: "直接输出", description: "不搜索参考资料，直接基于已有知识撰写（参考文献部分将省略）"},
    {label: "稍后补充", description: "先撰写内容，稍后你手动补充参考文献"}
  ]
})
```

## 第二步：根据选择处理

### 选项1：开启VPN后重试
- 等待用户确认后重新执行搜索

### 选项2：尝试其他来源
- 尝试使用不同的搜索源，如从 websearch 切换到 webfetch 直接访问已知的权威网站（如 Wikipedia、arXiv、官方文档）

### 选项3：用户指定来源
弹出第二个问题，让用户选择具体的来源类型：

```
question({
  header: "选择来源",
  question: "请选择要搜索的资料来源类型：",
  options: [
    {label: "学术论文", description: "搜索 arXiv、Google Scholar、Semantic Scholar 等学术平台"},
    {label: "官方文档", description: "搜索技术官方文档（如 PyTorch、TensorFlow、HuggingFace 等）"},
    {label: "维基百科", description: "搜索 Wikipedia 获取基础定义和背景"},
    {label: "GitHub", description: "搜索 GitHub 上的代码实现和项目文档"},
    {label: "技术博客", description: "搜索 Medium、知乎、CSDN 等技术博客"},
    {label: "自定义URL", description: "直接输入你想参考的网页链接"}
  ]
})
```

根据用户选择的来源类型，使用对应的搜索策略：
- **学术论文**：`websearch({ query: "site:arxiv.org 知识点名称" })`
- **官方文档**：`webfetch({ url: "https://pytorch.org/docs/..." })`
- **维基百科**：`webfetch({ url: "https://zh.wikipedia.org/wiki/知识点" })`
- **GitHub**：`websearch({ query: "site:github.com 知识点名称" })`
- **技术博客**：`websearch({ query: "知识点名称 教程 解析" })`
- **自定义URL**：使用 `question` 工具让用户输入具体 URL，然后用 `webfetch` 获取

### 选项4：直接输出
- 跳过搜索和参考文献部分，直接撰写内容
- 在文末注明"本文未包含参考文献，部分内容可能需要进一步验证"

### 选项5：稍后补充
- 先撰写内容
- 在参考文献部分留空，提示用户手动补充
