# dots — 静态首发版

这是可直接部署的静态网页版本。主页面为 `index.html`，不依赖构建工具或服务器。

## 上线方式（推荐：Vercel）

1. 注册并登录 [Vercel](https://vercel.com/)；可选择用 GitHub 登录。
2. 新建一个 GitHub 私有仓库，例如 `dots`。
3. 将这个 `dots-site` 文件夹的内容上传到仓库根目录。
4. 在 Vercel 点击 **Add New → Project**，导入该 GitHub 仓库。
5. Framework Preset 选择 **Other**，Build Command 保持为空，Output Directory 填 `.`。
6. 点击 Deploy。约一分钟后，会得到一个 `*.vercel.app` 的公开 HTTPS 链接。

## 自定义域名（可选）

在 Vercel 项目的 **Settings → Domains** 添加你购买的域名；随后按照页面提示在域名服务商处添加 DNS 记录。域名本身需要另行购买，部署不需要。

## 当前数据行为

计划、Dots、收藏与回顾暂时保存在访问者浏览器的 LocalStorage 中：

- 优点：零后端、零成本、数据不会在刷新页面后消失。
- 限制：换设备或清除浏览器数据后无法恢复，也无法与小程序同步。

下一阶段接入 Supabase 后，可使用邮箱 Magic Link 登录并实现跨设备同步；现有 `../dots-platform-starter` 已保留这一阶段的技术起点。
