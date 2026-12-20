# 星火启动器官网 · 更新源

这个仓库就是星火启动器的官网，同时充当客户端的更新源，由 GitHub Pages 托管。

- 站点地址：https://joker-toms.github.io/gnn-launcher-site/
- 客户端更新清单：https://joker-toms.github.io/gnn-launcher-site/update/latest.json
- 服务端补丁清单：https://joker-toms.github.io/gnn-launcher-site/update/server-patch.json

## 目录

```
index.html                 官网单页（样式与脚本内联，无构建步骤）
update/latest.json         客户端更新清单：客户端读它判断有没有新版本
update/server-patch.json   服务端补丁清单：服务端 /api/update 读它
.nojekyll                  关掉 Jekyll 处理，保证 update/*.json 原样返回
DEPLOY.md                  部署、发版与排错
```

安装包不入库：两个 zip 通过 GitHub Releases 分发，页面按钮走
`https://github.com/joker-toms/gnn-launcher-site/releases/latest/download/<文件名>`。

## 客户端接上更新源

便携目录的 `gnncfg\config.json`：

```json
{
  "UpdateCheckUrl": "https://joker-toms.github.io/gnn-launcher-site/update/latest.json",
  "LeaderboardServer": "https://你的排行榜服务地址"
}
```

## 服务端接上补丁源

```powershell
$env:GNN_PATCH_FEED='https://joker-toms.github.io/gnn-launcher-site/update/server-patch.json'
.\GNN.Server.exe
```

## 发一个新版本

1. 出包（客户端单文件 / 服务端目录版），签名、打 zip。
2. 在 Releases 新建一个 tag（如 `v0.0.17`），把两个包作为附件上传，文件名保持
   `GNN-Launcher-<版本>-win-x64.zip` 与 `GNN-Server-<版本>-win-x64.zip`，并设为 latest。
3. 改 `update/latest.json` 的 `version`；官网首页的版本号、下载卡片大小与 SHA-256 一起改。
4. 只发紧急修时：出补丁 zip，把补丁挂到 Release，改 `update/server-patch.json` 的
   `version` 为 `0.0.16-hotfixN`、`url` 指向补丁附件、`sha256` 填哈希（服务端主版本号不动）。
5. 提交推送，Pages 一两分钟自动更新；用浏览器 GET 一次 `update/latest.json` 确认是新内容。

细节见 `DEPLOY.md`。
