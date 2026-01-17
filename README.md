# Adams Hugo 主题

这是从 WordPress Adams 主题移植到 Hugo 的版本，保留了原主题的所有视觉效果。

## 特性

- ✅ 简洁优雅的设计
- ✅ 三种主题模式（默认/护眼/夜间）
- ✅ 完全响应式布局
- ✅ 代码高亮支持
- ✅ 三种评论系统可选（Twikoo/Artalk/Gitalk）
- ✅ PJAX 无刷新加载
- ✅ 图片查看器
- ✅ 时间相对显示

## 快速开始

### 1. 安装

```bash
cd your-hugo-site
git clone https://github.com/jkjoy/hugo-theme-adams themes/adams
```

### 2. 配置

编辑 `hugo.toml` 文件，设置主题：

```toml
theme = "adams"
```

### 3. 评论系统配置

在 `hugo.toml` 中选择并配置评论系统：

**使用 Twikoo：**

```toml
[params.comments]
  system = "twikoo"
  [params.comments.twikoo]
    envId = "https://your-twikoo-url"
    lang = "zh-CN"
```

**使用 Artalk：**

```toml
[params.comments]
  system = "artalk"
  [params.comments.artalk]
    server = "https://your-artalk-server"
    site = "我的站点"
```

**使用 Gitalk：**

```toml
[params.comments]
  system = "gitalk"
  [params.comments.gitalk]
    clientID = "your-github-client-id"
    clientSecret = "your-github-client-secret"
    repo = "your-repo"
    owner = "your-github-username"
    admin = ["your-github-username"]
    # 可选：用于代理 GitHub OAuth token 交换（部分环境否则可能出现 “Bad credentials”）
    # 例：proxy = "https://cors.isomorphic-git.org/https://github.com/login/oauth/access_token"
    # proxy = "https://your-proxy/https://github.com/login/oauth/access_token"
```

#### Gitalk 常见问题：Error: Bad credentials

- 检查 `clientID` / `clientSecret` 是否和 GitHub OAuth App 中的一致（填错/复制错会直接 401）。
- 确认 `repo` / `owner` 正确，且仓库已开启 Issues（Settings → Features → Issues）。
- 清理浏览器缓存的旧 token（DevTools → Application → Local Storage，删除 Gitalk 相关条目）后重新登录。
- 如果你所在网络/浏览器环境导致 OAuth token 交换请求失败，给 Gitalk 配置可用的 `proxy`（见上方注释）。

### 4. 创建内容

```bash
hugo new posts/my-first-post.md
```

### 5. 本地预览

```bash
hugo server -D
```

访问 http://localhost:1313

## 配置说明

详细的配置选项请查看 `hugo.toml` 文件中的注释。

## 原版主题

本主题移植自 [Adams WordPress Theme](https://github.com/Tokinx/Adams)

## 许可证

MIT License
