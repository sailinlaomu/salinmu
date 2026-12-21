# 弓箭手肉鸽 · 在线版

这个文件夹就是可以直接发布的「个人站点」，只有两个必要文件：

| 文件 | 说明 |
|---|---|
| `index.html` | 首页：开始游戏按钮、版本号、更新日志、操作说明 |
| `archer.html` | 游戏本体（= 弓箭手肉鸽v15.html，**固定用这个文件名**） |

以后更新：只用新的游戏文件**覆盖 `archer.html`**（首页的版本号/更新日志顺便改一下），链接不变。

---

## 发布到 GitHub Pages（免费，推荐）

1. 打开 <https://github.com> 注册 / 登录
2. 右上角 `+` → **New repository** → 名字填 `archer-game` → 选 **Public** → Create repository
3. 在新仓库页点 **uploading an existing file**，把 `index.html`、`archer.html`（`README.md` 可带可省）拖进去 → **Commit changes**
4. 仓库顶部 **Settings** → 左侧 **Pages**
5. Build and deployment：Source 选 **Deploy from a branch** → Branch 选 **main** / 目录 `/ (root)` → **Save**
6. 等 1～2 分钟刷新这个 Pages 页面，会出现一行
   `Your site is live at https://你的用户名.github.io/archer-game/`
7. 把这个地址发给朋友 🎉

### 以后更新版本
1. 打开仓库 → **Add file** → **Upload files** → 拖入新的 `archer.html`（同名覆盖）→ Commit
2. 要改首页文字的话，`index.html` 同样上传覆盖（也可以每次让鱼鱼顺手改）
3. 等 1 分钟左右，同一个链接生效；浏览器没变就 `Ctrl + F5` 强制刷新

> GitHub Pages 在国内部分网络可能慢或打不开。先让一位朋友用手机流量 + 家里宽带各试一次。

---

## 如果 GitHub Pages 打不开：Cloudflare Pages

1. 打开 <https://dash.cloudflare.com> 注册 / 登录
2. **Workers & Pages** → **Create** → **Pages** → **Upload assets**（Direct Upload）
3. 项目名字随便，比如 `archer`；把 `index.html` 和 `archer.html` 拖进去 → **Deploy site**
4. 得到 `https://archer.pages.dev` 之类的网址，发朋友
5. 以后更新：进这个项目 → **Create new deployment / Upload assets** → 再拖一次改好的文件就行

---

## 说明
- 游戏是单个 HTML，完全静音，不用安装，不用下载，点开就能玩。
- 存档存在浏览器的 localStorage（key `archer_rogue_save_v1`），换浏览器/清缓存会丢，正常。
- 想要「输入暗号才能看」：静态站的暗号只是防君子（源码里看得到）。真要挡人用 Cloudflare Access（邮箱验证码）。

---

✅ 已接入自动更新（由鱼鱼通过 GitHub API 直接上传 archer.html / index.html）。
