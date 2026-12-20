# 部署与发版（GitHub Pages 版）

仓库：`joker-toms/gnn-launcher-site`（public）
站点：<https://joker-toms.github.io/gnn-launcher-site/>

## 一、Pages 设置

1. 仓库 → Settings → Pages。
2. Source 选 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，Save。
3. 等 Actions/Pages 构建完成，访问站点地址；`update/latest.json` 应直接返回 JSON。

已经有 `index.html` 在仓库根，所以不需要构建命令，也不需要 workflow 文件。`.nojekyll` 用来避免 Jekyll 处理时忽略特殊目录或改写 JSON。

换自定义域名：Settings → Pages → Custom domain 填域名，然后到域名商加一条 CNAME 指向 `joker-toms.github.io`；同时在仓库根加一个 `CNAME` 文件写裸域名。启用 HTTPS 后客户端 `UpdateCheckUrl` 换成自己的域名更稳。

## 二、安装包放哪

GitHub Pages 只托管仓库里的静态文件，89 MB / 45 MB 的 zip 不适合入库，所以走 **Releases**：

1. 仓库 → Releases → Draft a new release。
2. Tag 例如 `v0.0.16`，标题写版本号。
3. 附件上传两个包，**文件名必须保持**：
   - `GNN-Launcher-0.0.16-win-x64.zip`
   - `GNN-Server-0.0.16-win-x64.zip`
4. 勾选 Set as the latest release，Publish。

页面的下载按钮指向 `releases/latest/download/<文件名>`，所以每次发新版只要文件名一致，链接不用改。想直接用命令行：

```powershell
gh release create v0.0.16 `
  "release\星火启动器-0.0.16-win-x64-20261220.zip#GNN-Launcher-0.0.16-win-x64.zip" `
  "release\星火排行榜服务端-0.0.16-win-x64-20261220.zip#GNN-Server-0.0.16-win-x64.zip" `
  --title "0.0.16" --notes "更新检测 + 官网"
```

（`gh` 需要先 `gh auth login`；没装 gh 就用网页拖拽上传。）

## 三、发版核对清单

1. 改版本号：`GNNInfo.cs` 的 `Version` 与 `installer\GNN-Setup.nsi` 的 `PRODUCT_VERSION`。
2. `dotnet build GNN.sln -c Release`；`dotnet test tests\GNN.Tests\GNN.Tests.csproj -c Release --filter "Category!=RealAcceptance"`（当前基线 456 通过）。
3. 发布客户端单文件 + 服务端目录版，签 `GNN.exe`，压缩成 zip。
4. 建 Release 并上传两个 zip（文件名按第二节）。
5. 改 `update/latest.json` 的 `version`（`notesUrl` 指回本站更新日志），必要时改首页版本号、大小、SHA-256。
6. 提交推送 → 等 Pages 更新 → 浏览器 GET `update/latest.json` 确认。
7. 只发紧急修：`tools\make-server-patch.ps1` 出补丁 zip → 挂到 Release → 改 `update/server-patch.json`（`version` 同号加 `-hotfixN`、`url` 指补丁附件、`sha256` 填哈希），服务端主版本号不动。

## 四、排错

| 现象 | 原因 / 处理 |
| --- | --- |
| `update/latest.json` 打开是 404 | Pages 还没构建完，或 Branch/目录选错；等 1–2 分钟再刷 |
| 返回的是 HTML 页面 | 少了 `.nojekyll` 或路径写错大小写（Pages 区分大小写） |
| 客户端一直「已是最新」 | `version` 没比当前版本高；同号带后缀（`0.0.16-hotfix1`）也算新，但只对补丁清单有效，客户端清单请直接抬版本号 |
| 下载按钮 404 | Release 没发布，或附件文件名和按钮里的不一致；确认是 latest release |
| 服务端说「未配置补丁清单」 | 没设 `GNN_PATCH_FEED`；设好重启，清单缓存 10 分钟 |
| 页面样式在本地正常、线上乱 | CSS/JS 是内联的，通常是被 Jekyll 处理；确认 `.nojekyll` 已提交 |

## 五、缓存

GitHub Pages 对静态文件有 CDN 缓存（约 10 分钟量级）。刚改完 `latest.json` 没生效时，先加随机参数 `?t=123` 试一次，确认是缓存而不是内容没推上去。客户端每次启动都会重新请求，不受浏览器缓存影响（HttpClient 默认不共享磁盘缓存）。
