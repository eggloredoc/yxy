# theme-yuexiyu 月汐予

深色科技风技术博客主题，面向 AI、代码与编程内容分享。适配 Halo 2.28+。

## 目录结构

```
├── theme.yaml              # 主题元数据
├── settings.yaml           # 主题设置表单
└── templates/
    ├── index.html          # 首页
    ├── post.html           # 文章详情
    ├── page.html           # 独立页面
    ├── archives.html       # 归档
    ├── categories.html     # 分类集合
    ├── category.html        # 分类归档
    ├── tags.html           # 标签集合
    ├── tag.html            # 标签归档
    ├── author.html         # 作者页
    ├── error.html          # 404
    ├── partials/           # 公共片段 header / footer
    └── assets/
        ├── css/style.css
        ├── js/main.js
        └── images/logo.png
```

## 本地运行

1. 安装 JDK 21；
2. 下载 Halo 2.28.x 社区版 jar；
3. 将本目录放入 Halo 工作目录的 `themes/` 下；
4. 启动 `java -jar halo.jar`，在后台启用本主题即可。
