+++

draft = false

title = '博客写作规范'
date = '2026-12-20T00:24:00+09:00'
lastmod = ''2026-12-20T00:24:00+09:00'
description = "为了保持博客风格统一、排版美观，制定的Markdown写作与排版规范"
categories = ["Blog"] 
tags = ["写作规范"] 

+++

## Windows PowerShell Code

### 常用命令

```powershell
cd D:\myblog #进入myblog文件夹
hugo server #启用hugo本地预览
```

### 新建`.md`文件

创建post (文章)

```powershell
hugo new content posts/<YYYY>/<YYYYMMDD>-<English_title>.md
```

>* 文章按首次发布日期归入对应年份文件夹。
>* 文件名使用 `YYYYMMDD-english_title.md` 格式。
>* 标题原则使用小写英文和数字。英文单词之间使用连字符 `_`，不是用空格。

创建moment (碎碎念)

```powershell
hugo new content posts/<YYYY>/<YYMMDDHHMM>.md
```

>* 碎碎念按首次发布日期归入对应年份文件夹。
>* 文件名使用 `YYYYMMDDHHMM.md` 格式



## Front Matter标准格式

文章顶部的Frontmatter是`.toml`格式，用 `+++` 包裹：

```markdown
+++

draft = true

title = ''
date = '{{ .Date }}'
lastmod = '{{ .Date }}'
description = ""
categories = ["categorie1","categories2"]
tags = ["tag1","tag2"]

+++
```
示例

```markdown
+++

draft = false #草稿模式，默认开启

title = 'Hello World' #标题
date = '2026-11-07T22:26:17+09:00' #发布日期，时间，时区
lastmod = '2026-11-07T22:26:17+09:00' #更新日期，时间，时区
description = "description test" #描述
categories = ["categorie1","categorie2"] #分类
tags = ["tag1","tag2"] #标签

+++
```



## 标题

文章的标题遵循以下层级

```
# 原则不使用
## 1. 二级标题
### 1.1 三级标题
#### 1.1.1 四级标题
```

标题格式的原则：

1. 不要使用一级标题`#`
2. 层级递进：遵循 `##` -> `###` -> `####`，不要跳级
3. 标题不要**加粗**或*倾斜*，尽可能简洁明了，不要使用长难句



## 图片

### 目录结构

所有文章图片需要放在 `static/images/` 的年份目录下：

```text
static/
└── images/
    ├── 2026/
    ├── 2027/
    └── 2028/
```

### 图片插入方式

markdown语法为：

```markdown
![图片描述](/images/2026/图片名.图片格式)
```



## 参考文献

1. [中文技术文档的写作规范](https://github.com/ruanyf/document-style-guide/tree/master), by [ruanyf ](https://github.com/ruanyf)
