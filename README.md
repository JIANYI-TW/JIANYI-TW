<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="logo.svg"><source media="(prefers-color-scheme: light)" srcset="logo-light.svg"><img src="logo.svg" alt="JIANYI.Lab" width="420"></picture></p>

# JIANYI

高雄的寬頻網路工程師。白天做網路維運和客戶服務，晚上維護自己架的東西。

我喜歡把日常會用到的小服務自己架起來：一開始只是能用，之後慢慢修到穩定、好維護、出問題看得懂。這個帳號底下大多是這類專案，程式碼多半是私人的，但服務本身都公開在跑，狀態頁上看得到。

## 現在公開在跑的

| 服務 | 做什麼 |
| --- | --- |
| [jianyi.tw](https://jianyi.tw) | 個人首頁，專案介紹都在這裡 |
| [status.jianyi.tw](https://status.jianyi.tw) | 公開服務的狀態、最近檢查時間與可用率 |
| [go.jianyi.tw](https://go.jianyi.tw) | 短網址，自己用的，不開放註冊 |
| [rss.jianyi.tw](https://rss.jianyi.tw) | 把中央社與公視的新聞合成一條 RSS，訂閱一條就好 |
| [brand.jianyi.tw](https://brand.jianyi.tw) | JIANYI.Lab 的品牌規範，logo 的由來與用法 |
| NTP 時間同步 | 伺服器在 `time.jianyi.tw`，也加入了 NTP Pool（`tw.pool.ntp.org`） |
| AdGuard Home DNS | 加密 DNS 在 `https://dns.jianyi.tw/dns-query`，擋廣告與追蹤網域 |

背後還有幾個不直接對外的小服務：每 5 分鐘檢查公開服務有沒有活著、異常時把通知寄到信箱、把交通與天氣的公開資料整理成自己好用的 API。這些在首頁的專案介紹裡有寫。

## 專案大概長這樣

- **網站與服務**：首頁、狀態頁、短網址、新聞 RSS、聯絡表單、品牌規範頁，多半跑在 Cloudflare Workers / Pages 上
- **監控與通知**：健康檢查、通知中繼、憑證到期提醒，異常時寄信，不用等有人回報
- **家裡**：Home Assistant、投影機桌面、憑證自動續期與備份
- **學習紀錄**：股票模擬與回測的程式，練手用，不下單

## 平常碰的東西

- 網路：寬頻維運、RouterOS、防火牆、NAT 與連線問題排查
- 系統：Debian、Docker Compose、Proxmox VE、Caddy、Cloudflare（Workers、Pages、Access）
- 開發：Node.js、TypeScript、NestJS、React、PostgreSQL、Prisma
- 家裡：Home Assistant、憑證自動續期、監控與備份

## 做事習慣

改之前先看清楚現況，改完要驗證。權限給到夠用就好，秘密不進 repo，公開的頁面只放必要的資訊。資料拿不到就標拿不到，不拿假數字充數。

## 聯絡

- 網站：[jianyi.tw](https://jianyi.tw)
- 留言：首頁右下角的聯絡表單，填好送出就好
