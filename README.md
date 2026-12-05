# APK 发布台

所有项目的安卓安装包索引。页面是静态的，直接读取本仓库根目录的 `releases.json`。

## 结构

- `index.html`：页面，纯静态，无构建步骤
- `releases.json`：发布数据，由各项目的发版脚本（`scripts/release.sh`）写入

## 数据来源

```
各项目私有仓库
   └─ GitHub Release（存放 .apk / .aab）
        └─ 发版脚本汇总 → 本仓库 releases.json
             ├─ 下载链接：Release 资产直链
             └─ 方案/原型/测试用例/测试报告：私有仓库里的 docs/iterations/... 路径
```

## 手改规则

- 不要手改 `releases.json` 里的 `projects`，会被下次发版覆盖
- 调整顺序、文案：改 `index.html`
- 删除某个旧版本：在对应项目的 Release 页面删除，脚本下次运行会同步掉

## 本地预览

```bash
cd app-release-site && python3 -m http.server 8080
```
