# szsz-market · 分发文件仓库

本仓库是「设置设置」Android TV 客户端的应急分发通道，只存放客户端读取的签名分发文件。

## 文件清单

仓库根目录只包含下列文件，以及 Git 常规的属性/忽略文件。

| 文件 | 说明 |
|---|---|
| `market-gateway.txt` | 服务端地址清单（r63 起为 SZM1 不透明封套）：宿主/端口不再以明文出现，新版客户端解码后按行序尝试；旧版不认。 |
| `market-gateway.txt.sig` | `market-gateway.txt` 的 detached 签名（Base64）。 |
| `roots.json` | 信任根证书包（JSON 对象），供恢复流程核对服务端身份。 |
| `roots.sig` | `roots.json` 的 detached 签名（Base64）。 |
| `apks.json` | 应用列表（JSON 对象），条目使用相对路径；供恢复流程获取应用包。 |
| `apks.sig` | `apks.json` 的 detached 签名（Base64）。 |
| `README.md` | 本说明文件。 |
| `LICENSE` | 许可文本。 |

## 文件校验

每个正文文件都配有同名 `.sig` 侧车文件。客户端使用内置公钥对正文的精确字节验签：验签通过才采用签名结论；r60 起验签不通过或 `.sig` 缺席时不再丢弃正文，而是把正文当候选来源，由服务器 `/api/v1/migration-status` 的放行记录决定是否采信。请勿修改正文文件字节，也不要在传输或检出时做换行转换。

## 反馈

问题反馈：请在本仓库的 Issues 入口提交（发布者联系方式：`<待补充>`）。
