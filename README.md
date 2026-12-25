<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-animated.svg">
    <source media="(prefers-color-scheme: light)" srcset="logo-light-animated.svg">
    <img src="logo-animated.svg" alt="JIANYI.Lab" width="440">
  </picture>
</p>

<h1 align="center">日出港灣，希望靠岸。</h1>

<p align="center">網路維運 · 自架服務 · 把系統顧穩</p>

<p align="center">
  <a href="https://jianyi.tw/">官網</a> ·
  <a href="https://jianyi.tw/tools/">工具</a> ·
  <a href="https://jianyi.tw/dns/">DNS</a> ·
  <a href="https://jianyi.tw/ntp/">NTP</a> ·
  <a href="https://jianyi.tw/go/">短網址</a> ·
  <a href="https://api.jianyi.tw/">API</a> ·
  <a href="https://jianyi.tw/brand/">品牌規範</a> ·
  <a href="https://jianyi.tw/status/">服務狀態</a> ·
  <a href="https://jianyi.tw/contact/">聯絡我</a>
</p>

<p align="center">
  <a href="https://jianyi.tw/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-jianyi.tw-f5b942?style=flat-square" alt="官網 jianyi.tw"></a>
  <a href="https://jianyi.tw/tools/"><img src="https://img.shields.io/badge/%E5%B7%A5%E5%85%B7-139-2bb3c0?style=flat-square" alt="工具 139"></a>
  <a href="https://api.jianyi.tw/"><img src="https://img.shields.io/badge/API%E5%B7%A5%E5%85%B7-112-2bb3c0?style=flat-square" alt="API 工具 112"></a>
  <a href="https://jianyi.tw/status/"><img src="https://img.shields.io/badge/%E6%9C%8D%E5%8B%99%E7%8B%80%E6%85%8B-status-f5b942?style=flat-square" alt="服務狀態"></a>
</p>

---

清晨的港灣，天還沒全亮，船已經在靠岸的路上。燈塔不說話，只是亮著；航道不張揚，只是通著。

JIANYI.Lab 就是這樣一個地方。它把寬頻網路的日常、家裡與雲端的自架服務，一件一件顧好、寫清楚、收進同一個網站裡。連線、路由、防火牆是它的日常，監控、備份、自動化是它的守夜。沒有華麗的口號——系統穩、話說明白、出事查得到原因，就是它給自己的標準。

一個網站、四種語言、139 個小工具、112 個 API 工具、九項公開服務，還有一群在背後默默跑的健康檢查與告警。這裡的每一樣東西，都是真的在跑、真的能用，也真的有人在顧。

> 把複雜留給自己，把簡單留給用的人。

## 九項公開服務

全部收在 [jianyi.tw](https://jianyi.tw/)，繁體中文、English、日本語、한국어四語都能用；每一種語言都是完整的功能，不是只翻一半。API 另有專屬入口 [api.jianyi.tw](https://api.jianyi.tw/)，文件在 [/api/](https://jianyi.tw/api/)。

| 服務 | 在做什麼 | 連結 |
| --- | --- | --- |
| 官網 | 專案與服務介紹，Lab 的門面 | [jianyi.tw](https://jianyi.tw/) |
| 工具 | 139 個本機小工具，資料不離開瀏覽器 | [/tools/](https://jianyi.tw/tools/) |
| DNS | 公開 DNS 服務與近期查詢資訊，每次打開即更新 | [/dns/](https://jianyi.tw/dns/) |
| NTP | 公開時間伺服器，加入 NTP Pool 公益分享 | [/ntp/](https://jianyi.tw/ntp/) |
| 短網址 | 把長連結縮短，附預覽與濫用防護 | [/go/](https://jianyi.tw/go/) |
| API | 112 個 API 工具，專屬入口 api.jianyi.tw，錯誤碼逐一詳細說明 | [api.jianyi.tw](https://api.jianyi.tw/) |
| 品牌規範 | 標誌的由來、用法、色票與母檔下載 | [/brand/](https://jianyi.tw/brand/) |
| 服務狀態 | 各服務即時狀態、檢查時間與可用率 | [/status/](https://jianyi.tw/status/) |
| 聯絡我 | 有事找 Lab，從這裡留言；錯誤編號會自動帶上 | [/contact/](https://jianyi.tw/contact/) |

背後還有資料介面、訪客統計、健康檢查與憑證到期提醒。異常時主動通知，不用等有人回報才發現——守夜的人，要比問題早一步醒來。

## 怎麼運作

- **自動部署**：程式推上 GitHub，Cloudflare 自動建置上線；測試沒過，就不部署。
- **安全優先**：全站 HTTPS、登入保護、人機驗證、限流與防護規則；秘密只放在該放的地方，不進 repo。
- **錯誤查得到**：每個錯誤都有代碼與編號，文件寫明原因、觸發條件與修法，聯絡時自動帶上。
- **監控告警**：服務每幾分鐘自檢一次，掛掉或恢復都會通知。
- **備份還原**：定期備份並實際演練還原，程式以 GitHub 為準，隨時能退回。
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

## English

**Sunrise over the harbour, hope comes ashore.**

Network operations · Self-hosted services · Keeping systems steady

Before the harbour is fully lit, the ships are already on their way in. JIANYI.Lab keeps that same quiet discipline: broadband networking by day — connectivity, routing and firewalls — and self-hosted services at home and in the cloud, gathered into one site in four languages, with 139 handy tools, 112 API tools, nine public services, and the monitoring and automation standing watch behind them. The API lives at [api.jianyi.tw](https://api.jianyi.tw/), with documentation at [jianyi.tw/api/](https://jianyi.tw/api/). Keep systems stable, explain things plainly, and make every failure traceable — complexity stays here; simplicity goes to the people using it.

- Website: https://jianyi.tw/en/
- Tools: https://jianyi.tw/en/tools/
- DNS / NTP: https://jianyi.tw/en/dns/ · https://jianyi.tw/en/ntp/
- Short links: https://jianyi.tw/en/go/
- API: https://api.jianyi.tw/ · Docs: https://jianyi.tw/en/api/
- Brand guidelines: https://jianyi.tw/en/brand/
- Service status: https://jianyi.tw/en/status/
- Contact: https://jianyi.tw/en/contact/

## 日本語

**港に朝日が昇り、希望が岸に着く。**

ネットワーク運用 · セルフホスト · システムを安定させる

港がまだ薄明かりのうちに、船はもう岸へ向かっています。JIANYI.Lab も同じ静けさで運用されています。ブロードバンドネットワークの日常——接続、ルーティング、ファイアウォール——と、自宅とクラウドで自ら構築・運用するサービスを、4言語対応の一つのサイトにまとめました。139の便利ツール、112のAPIツール、9つの公開サービス、そして背後で静かに見守る監視と自動化。API の入口は [api.jianyi.tw](https://api.jianyi.tw/)、ドキュメントは [jianyi.tw/ja/api/](https://jianyi.tw/ja/api/) です。複雑さはここに残し、シンプルさを使う人へ。

- ウェブサイト: https://jianyi.tw/ja/
- ツール: https://jianyi.tw/ja/tools/
- DNS / NTP: https://jianyi.tw/ja/dns/ · https://jianyi.tw/ja/ntp/
- 短縮リンク: https://jianyi.tw/ja/go/
- API: https://api.jianyi.tw/
- ブランドガイドライン: https://jianyi.tw/ja/brand/
- サービス状況: https://jianyi.tw/ja/status/
- お問い合わせ: https://jianyi.tw/ja/contact/

## 한국어

**항구에 해가 뜨고, 희망이 해안에 닿기를.**

네트워크 운영 · 셀프 호스팅 · 시스템을 안정적으로

항구가 아직 다 밝아지기 전에, 배는 이미 해안을 향해 오고 있습니다. JIANYI.Lab도 같은 조용한 규율로 운영됩니다. 브로드밴드 네트워크의 일상——연결, 라우팅, 방화벽——과 집과 클라우드에서 직접 구축하고 운영하는 서비스를 4개 언어로 하나의 사이트에 모았습니다. 139개의 도구, 112개의 API 도구, 9개의 공개 서비스, 그리고 뒤에서 조용히 지켜보는 모니터링과 자동화. API 입구는 [api.jianyi.tw](https://api.jianyi.tw/), 문서는 [jianyi.tw/ko/api/](https://jianyi.tw/ko/api/)입니다. 복잡함은 여기에 남기고, 단순함은 사용하는 사람에게.

- 웹사이트: https://jianyi.tw/ko/
- 도구: https://jianyi.tw/ko/tools/
- DNS / NTP: https://jianyi.tw/ko/dns/ · https://jianyi.tw/ko/ntp/
- 짧은 링크: https://jianyi.tw/ko/go/
- API: https://api.jianyi.tw/
- 브랜드 가이드라인: https://jianyi.tw/ko/brand/
- 서비스 상태: https://jianyi.tw/ko/status/
- 문의: https://jianyi.tw/ko/contact/

---

<p align="center">© JIANYI.Lab · 日出港灣，希望靠岸。</p>
