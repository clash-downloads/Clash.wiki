# Clash for Windows 之后，Clash Verge Rev 怎么选

**Clash for Windows** 停更不是传闻，是既成事实。安装包还在网上飞，不代表它还能安全地当主力：驱动/核心跟不上、新协议导入失败、遇到系统更新更容易蓝屏或卡住代理。

本页假设你还捏着 CFW，想知道「备份留哪、人迁哪」。

## 迁移对照

| 你还在用 | 迁到 | 为什么 |
|---|---|---|
| [[Clash-for-Windows|Clash for Windows]] | [[Clash-Verge-Rev|Clash Verge Rev]] | 最接近「一个桌面窗口管订阅 + 代理」的习惯 |
| [[Clash-Verge|Clash Verge]] | [[Clash-Verge-Rev|Clash Verge Rev]] | 同系列续作，配置思路接近 |
| 想换新 UI | [[FlClash|FlClash]] | 跨平台，学习成本另算 |
| 安卓一起换 | [[Clash-Meta-For-Android|Clash Meta for Android]] | 别继续用 [[Clash-for-Android|Clash for Android]] |

Mac 用户若来自 [[ClashX|ClashX]]，优先试 [[ClashX-Meta|ClashX Meta]]；要完整设置面板仍建议 Verge Rev。

## 搬家时别忘了这些文件

- 旧 CFW 的订阅 URL（在 Profiles 里，未必写在桌面便签上）。  
- 你手工改过的规则 / 绕过列表——新客户端里用「覆写」或订阅外规则重新加一遍。  
- 端口习惯（7890 等）：换客户端后若浏览器插件还写死旧端口，会表现为「客户端绿灯、网页不通」。

具体点击路径见：[[Clash-for-Windows|Clash for Windows]]（备份说明）和 [[Clash-Verge-Rev|Clash Verge Rev]]（新环境）。

## 迁完再考虑的其它客户端

不是必装：[[Bettbox|Bettbox]] · [[Clash-Nyanpasu|Clash Nyanpasu]] · [[Sparkle|Sparkle]] · [[Clash-Mi|Clash Mi]] · [[Karing|Karing]] · [[ClashX-Meta|ClashX Meta]] · [[Surfboard|Surfboard]] · [[v2rayN|v2rayN]] · [[v2rayNG|v2rayNG]] · [[V2rayU|V2rayU]]

## 迁完怎么验收

1. 旧 CFW 完全退出（托盘图标没有）。  
2. 新客户端里订阅更新成功，节点数量和机场后台大致一致。  
3. 浏览器不装插件也能上网（先靠系统代理）；再按需开 TUN。  
4. 国内站点没有被莫名代理——规则模式应直连国内，异常再查 DNS / 假墙规则。

若验收失败，优先回 [[Clash-Verge-Rev]] 页看日志位置，而不是立刻再下一个客户端。

## 订阅可以先从这些瞅瞅

- **扬帆云**：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。 → [打开](https://clash-downloads-github.affout.com/yangfanyun/)
- **疾风云**：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。 → [打开](https://clash-downloads-github.affout.com/jfcloud/)
- **大哥云**：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。 → [打开](https://clash-downloads-github.affout.com/dageyun/)
- **龙猫云**：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。 → [打开](https://clash-downloads-github.affout.com/totorocloud/)
- **肥猫云**：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。 → [打开](https://clash-downloads-github.affout.com/fatcatcloud/)
