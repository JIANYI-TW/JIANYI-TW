<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-animated.svg">
    <source media="(prefers-color-scheme: light)" srcset="logo-light-animated.svg">
    <img src="logo-animated.svg" alt="JIANYI.Lab" width="440">
  </picture>
</p>

<p align="center"><strong>日出港灣，希望靠岸。</strong></p>
<p align="center">網路維運 · 自架服務 · 把系統顧穩</p>

<p align="center">
  <a href="https://jianyi.tw/">官網</a> ·
  <a href="https://jianyi.tw/tools/">工具</a> ·
  <a href="https://jianyi.tw/status/">服務狀態</a> ·
  <a href="https://jianyi.tw/brand/">品牌規範</a> ·
  <a href="https://jianyi.tw/contact/">聯絡我</a>
</p>

<p align="center">
  <a href="https://jianyi.tw/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-jianyi.tw-f5b942?style=flat-square" alt="官網"></a>
  <a href="https://jianyi.tw/tools/"><img src="https://img.shields.io/badge/%E5%B7%A5%E5%85%B7-139-2bb3c0?style=flat-square" alt="工具 139"></a>
  <a href="https://jianyi.tw/status/"><img src="https://img.shields.io/badge/%E6%9C%8D%E5%8B%99%E7%8B%80%E6%85%8B-status-2bb3c0?style=flat-square" alt="服務狀態"></a>
  <a href="https://jianyi.tw/brand/"><img src="https://img.shields.io/badge/%E5%93%81%E7%89%8C%E8%A6%8F%E7%AF%84-brand-f5b942?style=flat-square" alt="品牌規範"></a>
</p>

---

我是做寬頻網路的，平常處理連線、路由、防火牆，也把家裡和雲端的服務自己架、自己顧。
JIANYI.Lab 是這些東西的集合：一個網站、四種語言、139 個小工具，還有一堆在背後默默跑的監控與自動化。

做事的想法很簡單：系統要穩，說明要白話，出事要查得到原因。
把複雜留給自己，把簡單留給用的人。

## 公開服務

全部收在同一個網站 [jianyi.tw](https://jianyi.tw/)，繁體中文、English、日本語、한국어四語都能用。

| 服務 | 在做什麼 | 連結 |
| --- | --- | --- |
| 官網 | 專案與服務介紹，Lab 的門面 | [jianyi.tw](https://jianyi.tw/) |
| 工具 | 139 個本機小工具，資料不離開瀏覽器 | [jianyi.tw/tools](https://jianyi.tw/tools/) |
| DNS | 公開 DNS 服務與近期查詢資訊 | [jianyi.tw/dns](https://jianyi.tw/dns/) |
| NTP | 公開時間伺服器，也加入 NTP Pool 分享 | [jianyi.tw/ntp](https://jianyi.tw/ntp/) |
| 短網址 | 把長連結縮短，方便分享 | [jianyi.tw/go](https://jianyi.tw/go/) |
| API | 公開 API 文件，每個錯誤碼都有詳細說明 | [jianyi.tw/api](https://jianyi.tw/api/) |
| 品牌規範 | 標誌的由來、用法與母檔下載 | [jianyi.tw/brand](https://jianyi.tw/brand/) |
| 服務狀態 | 各服務即時狀態、檢查時間與可用率 | [jianyi.tw/status](https://jianyi.tw/status/) |
| 聯絡我 | 有事找我，從這裡留言 | [jianyi.tw/contact](https://jianyi.tw/contact/) |

背後還有資料 API、訪客統計、健康檢查與憑證到期提醒，異常時主動通知，不用等有人回報才發現。

## 怎麼運作

- **自動部署**：程式推上 GitHub，Cloudflare 自動建置上線；測試沒過，就不部署。
- **安全優先**：全站 HTTPS、登入保護、人機驗證、限流與防護規則，秘密只放在該放的地方，不進 repo。
- **錯誤查得到**：每個錯誤都有代碼與編號，文件寫明原因與修法，聯絡時自動帶上。
- **監控告警**：服務每幾分鐘自檢一次，掛掉或恢復都會通知。
- **備份**：設定與文件定期備份，程式以 GitHub 為準，隨時能還原。
- **免費額度內**：盡量用免費方案把事情做好，不為了炫技多花錢。

## 平常碰的東西

| 領域 | 工具 |
| --- | --- |
| 網路 | RouterOS、防火牆、NAT、VPN、連線問題排查 |
| 系統 | Debian、Docker Compose、Proxmox VE、Caddy |
| 雲端 | Cloudflare Workers、Pages、Access、D1、KV |
| 開發 | Node.js、TypeScript、Astro、NestJS、React、PostgreSQL、Prisma |
| 家裡 | Home Assistant、憑證自動續期、監控與備份 |

<details>
<summary><strong>做事習慣</strong></summary>

<br>

改之前先看清楚現況，改完要驗證，不憑感覺說完成。
權限給到夠用就好，公開頁面只放必要的資訊。
資料拿不到就標拿不到，不拿假數字充數。
正在跑的東西不亂改；要改，先想好退路。

</details>

## 聯絡

- 網站：[jianyi.tw](https://jianyi.tw/)
- 留言：[聯絡我](https://jianyi.tw/contact/)，填好送出就好
- 服務異常：先看 [服務狀態](https://jianyi.tw/status/)，多半已經在處理了
- ORCID：[orcid.org/0009-0006-4855-3378](https://orcid.org/0009-0006-4855-3378)

---

<p align="center">© JIANYI.Lab · 日出港灣，希望靠岸</p>

---

## English

**Sunrise over the harbour, hope comes ashore.**

Network operations · Self-hosted services · Keeping systems steady

I work in broadband networking — connectivity, routing and firewalls — and I self-host and maintain services at home and in the cloud. JIANYI.Lab brings them together in one site, in four languages, with 139 handy tools and the monitoring and automation running quietly behind them.

Keep systems stable, explain things plainly, and make failures traceable. Complexity stays with me; simplicity goes to the people using it.

- Website: https://jianyi.tw/
- Tools: https://jianyi.tw/tools/
- DNS / NTP: https://jianyi.tw/dns/ · https://jianyi.tw/ntp/
- Short links: https://jianyi.tw/go/
- API docs: https://jianyi.tw/api/
- Brand guidelines: https://jianyi.tw/brand/
- Service status: https://jianyi.tw/status/
- Contact: https://jianyi.tw/contact/
