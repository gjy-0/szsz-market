# LEGACY · 1.x 时代的说明（原样保留，仅作历史参考）

> 仓库已从 `market` 改名为 `szsz-market`；本文件内容描述的是 1.x 客户端（隐藏面板里的 Gitee 备用线路）做法，2.0 客户端已改为「签名路标 + /update-app」体系。

# 设置设置 · Gitee 备用下载线路

这个仓库只做一件事：给「设置设置」App 的隐藏面板里那条 **Gitee 线路一** 提供下载/更新入口。
App 不接受这里的内容当市场线路，只把它当成一条「下载安装包」的旁路。

## 用户怎么用

1. 打开「设置设置」，长按进入隐藏面板（设置设置 → 网络面板）。
2. 点 **Gitee线路一**。
3. App 会读取本仓库根目录的 `latest.json`：
   - 版本比手机上的新 → 自动下载、校验 SHA-256、拉起安装；
   - 已经是最新 → 直接提示「已是最新版本」；
   - 想手动看仓库 → 按遥控器「确定」键打开本仓库页面。

下载来源是本仓库 Releases 里的 APK 附件，不是 raw 文件（Gitee 对 >10MB 的 raw 匿名下载要登录，附件没有这个问题）。

## 维护者怎么发新版本（改包/升级都走这套）

1. 改代码，把 `app/build.gradle` 里的 `versionCode` **加一**、`versionName` 跟着改（版本号只能涨，不能退）。
2. `gradlew.bat assembleRelease` 出签名包。
3. 在 Gitee 上新建 Release，tag 用 `v<版本名>`，把 APK 作为附件上传（文件名保持 `shezhishezhi-<版本名>.apk`）。
4. 改本仓库根目录的 `latest.json`：`versionName`、`versionCode`、`size`、`sha256`、`url`、`updated_at` 全部对齐新包。
5. 提交。App 下次点 Gitee 线路一就会看到新版本。

`size` 和 `sha256` 必须与附件字节完全一致，否则 App 会判定校验失败并删掉下载的包。

## 20 年不失联的硬约束（别改）

- 用户名 `gjy_0`、仓库名 `market`、默认分支 `master`、文件路径 `/latest.json` —— 这四样在 App 里是**编译期写死**的，改了就等于让老版本失联。
- 仓库必须是**公开**仓库（私有仓库匿名下载要登录）。
- 每次发版都新建 Release 并保留旧 Release，不要删旧 tag：老设备可能还停在旧版本。
- `latest.json` 永远指向「当前最新版」，不要指向历史版本。
- 单包不要超过 100MB（Gitee Release 单附件上限），免费仓库总量 500MB，定期清理无用附件。

## 这条线路的边界

- Gitee 附件下载**不支持断点续传**（服务器不认 Range），网络中断就得整包重下；APK 只有 3MB，影响很小。
- Gitee Pages 已经下架，所以这里不可能挂网页，只能 raw 文件 + Release 附件。
- 老设备（Android 4.2/4.4）的证书库可能不认识 Gitee 用的 TrustAsia 根证书，App 里已经内置了 7 张公开根证书做兜底；但系统 WebView 太老时也可能出现 TLS 握手失败，此时用「浏览器打开仓库页面」手动下载即可。

