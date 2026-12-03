# glass-onepage

暗色玻璃拟态单页演示 · 纯 HTML 单文件，无框架无构建。

## 结构

```
index.html   # 全部内容：内联 CSS，无外部依赖（仅字体走自托管镜像）
```

打开 `index.html` 即可预览；改动只在 `<style>` 的 `:root` 变量和文案中。

## 上线到 GitHub Pages

1. 仓库 **Settings → Pages**
2. **Source** 选 `Deploy from a branch`
3. 分支选 `main`，目录选 `/ (root)`，Save
4. 约 1–2 分钟后访问 `https://yre889.github.io/glass-onepage/`

## 绑定自定义域名

以 `glass.example.com` 为例（示例域，换成自己的）：

**1. 仓库内加 CNAME 文件**

在 `main` 根目录新建文件 `CNAME`，内容只有一行域名：

```
glass.example.com
```

**2. 配 DNS 记录**（在域名服务商控制台）

| 类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| CNAME | glass（子域前缀） | yre889.github.io |

若用根域（`example.com`）而非子域，CNAME 不允许挂在根域，改用 A 记录指向 GitHub Pages 的四个 IP：

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**3. 在 GitHub 填域名**

Settings → Pages → **Custom domain** 填 `glass.example.com` → Save，等 DNS 检查通过（通常几分钟到 24 小时）。

**4. 开 HTTPS**

证书签发后勾选 **Enforce HTTPS**。根域用 A 记录时同样支持。

**5. 注意**

- 启用自定义域名后，原 `yre889.github.io/glass-onepage` 地址会自动 301 跳到新域名
- 不要在 DNS 里给同一子域同时配 CNAME 和 A 记录，会冲突
- 换域名时记得同步改仓库里的 `CNAME` 文件，否则每次部署会被 GitHub 重置

## 换配色

只改 `index.html` 顶部这几个变量即可全局生效：

| 变量 | 作用 | 默认值 |
| --- | --- | --- |
| `--bg` | 页面底色 | `#07080d` |
| `--txt` | 主文字 | `#eef1f8` |
| `--sub` | 次要文字 | `#9aa3b8` |
| `--accent` | 主强调色 | `#7c9cff` |
| `--accent2` | 副强调色 | `#c084fc` |

背景光斑颜色在 `.b1 / .b2 / .b3` 三条规则里。
