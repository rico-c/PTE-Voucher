# 最新PTE考试报名优惠码2027

一个讲清楚 **PTE 报名流程** 与 **优惠券领取 / 使用流程** 的静态落地页。

- 纯静态单页：`index.html`，无构建步骤、无依赖
- 深色 editorial 风格，金色点缀，衬线大标题
- 交互：滚动揭示、考试费用估算器（次数 / 折扣联动）、FAQ 手风琴、移动端适配
- 转化：微信扫码领取 88 折优惠码（企业微信二维码，见 `assets/rico-qr.png`）

## 领取 88 折优惠码

微信扫码添加优秀PTE 企业微信，发送「报名优惠码」即可领取。**领码不收费**，报名全程指导与备考免费辅导同样免费；
优惠码适用于 PTE Academic、PTE Academic UKVI、PTE Core，限中国地区（含港澳台）考点使用。

![优秀PTE 企业微信二维码：扫码领取 PTE 报名 88 折优惠码](./assets/rico-qr.png)

> 图片文件为 `assets/rico-qr.png`，与落地页 `#claim` 区块共用同一张图，替换时改这一个文件即可。

规则细节与常见问题，见官方攻略：
[PTE 报名 88 折优惠码：领取方式与报名全流程（2026）](https://pte.youshowedu.com/zh/blogs/pte-youhui-ma-baoming-shiyong-gonglue-2026)

[PTE 报名完整流程图解 2026](https://pte.youshowedu.com/zh/blogs/pte-test-booking)

## 本地预览

直接用浏览器打开 `index.html`，或起一个静态服务：

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## 部署到 GitHub Pages

仓库已开启 Pages，发布源为 **`main` 分支根目录**，推送即自动构建：

- 站点地址：<https://rico-c.github.io/PTE-Voucher/>
- 分支与目录：`main` / `/ (root)`（见 Settings → Pages）

之后每次改动只需：

```bash
git add .
git commit -m "update: 内容调整"
git push
```

> `.nojekyll` 已包含，避免 Jekyll 处理静态资源；`robots.txt` 与 `sitemap.xml` 已按上面的站点地址写好。
> 若将来绑定自定义域名，记得同步修改这两个文件里的 URL。

## 内容维护

| 位置 | 说明 |
| --- | --- |
| 二维码 | `assets/rico-qr.png`（取自 pte.youshowedu.com/rico.png，企业微信名片）；本 README 以 Markdown 图片直接渲染 |
| 二维码落位 | Hero 票券卡的「扫码领取」按钮 → `#claim` 区块右侧 `figure.qr-card` |
| 考费价格 | 估算器 `#testType` 的 `value`（Academic / UKVI / Core 2252，Home 1918） |
| 折扣力度 | 估算器 `#rate`（88 / 90 / 85 折），当前默认 88 折 |
| 文案口径 | 参考官方攻略：[PTE 报名 88 折优惠码：领取方式与报名全流程（2026）](https://pte.youshowedu.com/zh/blogs/pte-youhui-ma-baoming-shiyong-gonglue-2026) |
| 停用 / 删除某条 FAQ | 直接增删 `<details>` 块 |

## 免责声明

本页由优秀PTE 整理，**非培生官方页面**，不代办报名、不承诺分数。价格、改期退考政策与优惠码适用规则均以
[pearsonpte.com.cn](https://www.pearsonpte.com.cn/) 官方结算页与条款为准。
