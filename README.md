# PTE Voucher

一个讲清楚 **PTE 报名流程** 与 **优惠券领取 / 使用流程** 的静态落地页。

- 纯静态单页：`index.html`，无构建步骤、无依赖
- 深色 editorial 风格，金色点缀，衬线大标题
- 交互：滚动揭示、优惠码一键复制、考试费用估算器（次数 / 折扣联动）、FAQ 手风琴、移动端适配

## 本地预览

直接用浏览器打开 `index.html`，或起一个静态服务：

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## 部署到 GitHub Pages

### 方式一：GitHub Actions（推荐，仓库已内置 workflow）

1. 推送代码到 `main`：

   ```bash
   git add .
   git commit -m "feat: PTE voucher landing page"
   git push -u origin main
   ```

2. 打开仓库 **Settings → Pages**，把 **Source** 设为 **GitHub Actions**。
3. 推送后 workflow `Deploy to GitHub Pages` 会自动跑完，站点地址为：
   `https://rico-c.github.io/PTE-Voucher/`

### 方式二：从分支根目录发布

**Settings → Pages → Source** 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存即可。

> `.nojekyll` 已包含，避免 Jekyll 处理静态资源出问题。

## 内容维护

| 位置 | 说明 |
| --- | --- |
| 优惠码示例 `YSPTE-88` | `index.html` 中 `#codeText`，替换为实际发放的码 |
| 考费价格 | 估算器 `#testType` 的 `value`（Academic / UKVI / Core 2252，Home 1918） |
| 停用 / 删除某条 FAQ | 直接增删 `<details>` 块 |
| CTA 跳转 | 「去优秀PTE 领券」指向 `https://pte.youshowedu.com`，可换成实际领券页 |

## 免责声明

本页为第三方信息整理，**非培生官方页面**，不代办报名、不承诺分数。价格、改期退考政策与优惠码适用规则均以
[pearsonpte.com.cn](https://www.pearsonpte.com.cn/) 官方结算页与条款为准。
