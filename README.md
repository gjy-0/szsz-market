# szsz-market · 「设置设置」公开路标仓

本仓库只做一件事：给 Android TV 盒子上的「设置设置」（包名 `s.z.s.z`）客户端提供**签名路标**。
客户端先取 `market-gateway.txt`，再用编译期内置的 RSA-4096 公钥验证 `market-gateway.txt.sig`，
**只有验签通过**才会读取正文里的服务器地址；没签名、签名坏、字节不一致，一律当没有路标。

- Gitee 镜像：`gjy_0/szsz-market`，默认分支 `master`
- GitHub 镜像：`gjy-0/szsz-market`，默认分支 `main`
- 两仓内容完全相同、互为主备；旧仓 `market` 已废弃（2.0 客户端不再读取）。

## 文件契约（路径与文件名永久锁定，改了等于让设备失联）

| 文件 | 说明 |
|---|---|
| `market-gateway.txt` | 路标正文：`#` 开头为注释；正文每行一个服务器基址；首行可用者优先；≤ 4096 字节 |
| `market-gateway.txt.sig` | 对**正文精确字节**的 `SHA256withRSA` 签名，Base64、64 列折行、末尾一个换行 |
| `LEGACY-README-1x.md` | 1.x 时代（隐藏面板 Gitee 备用线路 / `latest.json`）的历史说明，仅存档 |
| `LEGACY-_run_gw.txt` | 1.x 时代路标正文副本，仅存档 |

> `.gitattributes` 已写 `* -text`：这两个文件必须按原始字节入库/检出，**不要让 Git 做换行转换**（CRLF 会让签名失效）。

## 换服务器 / 换地址的做法

1. 在项目工程里改 `tools/platform-hosts.local.json`（仓库坐标唯一来源）。
2. 重新封 APK 内置锚点：`tools\set-anchors.ps1`（会重封 `GatewayAnchors.java` 的两条密文，并提示刷新总控台台账哈希）。
3. 重签路标：
   ```powershell
   C:\O_DS_Tool\_shots\signer.exe sign-anchor --in market-gateway.txt --key F:\keys\szsz\market.jks --storepass <口令> --out market-gateway.txt.sig
   ```
4. 发布到两个仓库（同一套脚本，token 只从环境变量读）：
   ```powershell
   $env:GITEE_TOKEN  = '...'; powershell -NoProfile -File tools\publish-gateway.ps1 -Api gitee  -SigFile dist\anchor\market-gateway.txt.sig
   $env:GITHUB_TOKEN = '...'; powershell -NoProfile -File tools\publish-gateway.ps1 -Api github -SigFile dist\anchor\market-gateway.txt.sig
   ```
5. 本机自检（必须 OK 再让设备去取）：
   ```powershell
   C:\O_DS_Tool\_shots\signer.exe verify -any -manifest market-gateway.txt -sig market-gateway.txt.sig -pub signer\keys\market_pub.pem
   ```

## 客户端行为（供维护者对照）

- 寻址顺序：手选 → 24h 缓存 → Gitee 路标 → GitHub 路标 → 候选 → 手输/二维码；隐藏域名是最后一位。
- 收到任意 HTTP 回应（含 429/502/503）都算「平台活着」，不判死、不碰隐藏域名。
- 两仓任意一个可用即可；两个都无回音时才按暴露预算低频尝试隐藏域名。

## 安全边界

- 本仓库是**公开**的，永远不要放私钥、口令、服务器内部凭据、客户数据。
- 私钥只在离线 U 盘；这里只有公钥与签名结果。
