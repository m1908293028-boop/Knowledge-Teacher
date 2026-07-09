# 图片下载流程

本文件定义了从参考文献获取图片的标准流程。此流程是前置研究的固定步骤。

## 流程

### 步骤一：访问参考文献网页

使用搜索工具访问参考文献的网页版本（如 arXiv HTML 版本）。

### 步骤二：检查是否有图片

在网页中查找 `<img>` 标签，判断是否存在与知识点相关的图片。

**判断标准**：
- 图片是架构图、流程图、公式推导图、实验结果图
- 图片内容与当前讲解的知识点直接相关
- 图片能帮助读者更直观地理解抽象概念

**排除**：
- 作者头像、机构 logo 等装饰性图片
- 与知识点无关的图片

### 步骤三：下载图片（如有）

如果存在相关图片，使用 `bash` 工具下载：

```bash
# 创建 images 目录
mkdir -p images

# 下载图片（Windows PowerShell）
Invoke-WebRequest -Uri "图片URL" -OutFile "images/文件名.png"

# 下载图片（Linux/macOS）
curl -o images/文件名.png "图片URL"
```

**保存位置**：
- HTML 输出：`<输出目录>/images/`
- Markdown 输出：`<文档同级目录>/images/`
- 文件名：有意义的英文名称，如 `rag-architecture.png`

### 步骤四：引用图片

在输出文档中引用下载的图片：

HTML：
```html
<figure>
    <img src="images/rag-architecture.png" alt="RAG 架构图" style="max-width: 100%;">
    <figcaption>图 1：RAG 架构概览（来源：Lewis et al., 2020）</figcaption>
</figure>
```

Markdown：
```markdown
![RAG 架构图](images/rag-architecture.png)
*图 1：RAG 架构概览（来源：Lewis et al., 2020）*
```

### 步骤五：跳过（如无图片）

如果参考文献中没有相关图片，直接跳过此步骤，继续后续流程。
