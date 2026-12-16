# vpngate-jp-sub

日本住宅 IP 的 Mihomo（Clash）订阅，JP 单池，每 3 小时自动刷新。

订阅链接（导入客户端）：

- `https://raw.githubusercontent.com/llisqq/vpngate-jp-sub/main/vpngate-jp.yaml`
- 备用 CDN：`https://cdn.jsdelivr.net/gh/llisqq/vpngate-jp-sub@main/vpngate-jp.yaml`

## 这是什么

节点来源是筑波大学 VPN Gate 公开学术项目的志愿者清单。生成脚本用
ip-api 的 proxy/hosting 字段筛掉机房段，只留日本家庭宽带出口，每国
取前 8 个，组成 `自动切换-JP` 测速组。节点是志愿者家里的宽带，说死
就死，靠每 3 小时重跑续命；拉不到清单或筛完 0 节点时不覆盖旧文件。

生成脚本来自 [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)
（MIT），`scripts/build_clash.py`，玩法与纪律见该仓库的 `SKILL.md`。

## 导入

客户端内核必须是 **Mihomo ≥ 1.19.34** 才认 OpenVPN 出站（FlClash
最新版可以；老版 Clash Meta 安卓不行，导入会全红）。把上面任一链接
当订阅导入，订阅自动更新间隔设为 3 小时以内。

## 纪律（别跳过）

- 流量经陌生人家里的电脑，节点运营者能看到目标 IP（内容有 TLS 护着）。
  **重要账号、密码、支付永远别走这条线**，只配侦察、比价这类短活。
- 注册、登录怕中途换 IP 的活，开工前在组里手动钉死一个节点，全程不换。
- 日本池子天生就薄，一轮也就 8 个上下入池；速度不稳，不适合大流量下载。
- 不承诺解锁流媒体或通过任何风控——志愿者 IP 都在公开清单上，可能被标记。
