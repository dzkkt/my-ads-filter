# My Ads Filter

ตัวกรองโฆษณาสำหรับเว็บไทย — เบา อ่านง่าย ใช้งานร่วมกับ ad blocker ยอดนิยม  
*A curated, lightweight ad-blocking filter list for Thai websites.*

[![License: MIT](https://img.shields.io/badge/License-MIT-2F9E44?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/dzkkt/my-ads-filter?style=flat-square)](https://github.com/dzkkt/my-ads-filter/commits/main)

## 📥 สมัครใช้งาน

| List | Description | Works with | Install | Direct link |
|:---:|---|---|:---:|:---:|
| **My Ads Filter** | บล็อกโฆษณาวิดีโอ แบนเนอร์ ป๊อปอัป แถบลอย และลิงก์ย่อบนเว็บไทย | ![uBO](https://img.shields.io/badge/uBO-Full-F5A623?style=flat-square) ![AdGuard](https://img.shields.io/badge/AdGuard-Most-2F9E44?style=flat-square) ![Brave](https://img.shields.io/badge/Brave-Basic-FB542B?style=flat-square) ![ABP](https://img.shields.io/badge/ABP-Basic-CE2722?style=flat-square) | [ติดตั้ง](https://subscribe.adblockplus.org/?location=https://raw.githubusercontent.com/dzkkt/my-ads-filter/main/thai-ads.txt&title=my%20ads%20filter) | [Raw][raw] |

[raw]: https://raw.githubusercontent.com/dzkkt/my-ads-filter/main/thai-ads.txt

**Raw URL** — คัดลอกไปวางในช่อง Custom filter:

```text
https://raw.githubusercontent.com/dzkkt/my-ads-filter/main/thai-ads.txt
```

> ใช้ได้กับ uBlock Origin, AdGuard, Brave Shields และ Adblock Plus — ดูขั้นตอนด้านล่าง

*Full = รองรับกฎทั้งหมดของลิสต์นี้ · Most = รองรับกฎส่วนใหญ่ · Basic = รองรับกฎพื้นฐาน (กฎ `$redirect` ใน network rules อาจถูกข้าม)*

<a id="install"></a>

## 🛠 ติดตั้ง

<details>
<summary><b>uBlock Origin</b> — แนะนำ</summary>

1. เปิด Dashboard → **Filter lists**
2. เลื่อนลงล่างสุด → **Import…**
3. วาง Raw URL → กด **Apply changes**
</details>

<details>
<summary><b>AdGuard</b> — Extension / App</summary>

1. เปิด Settings → **Filters** → **Custom**
2. กด **Add custom filter**
3. วาง Raw URL → ตั้งชื่อ → กด **Add**
</details>

<details>
<summary><b>Brave Shields</b></summary>

1. เปิด `brave://settings/shields/filters`
2. กด **Add custom filter list**
3. วาง Raw URL → กด **Add**
</details>

<details>
<summary><b>Adblock Plus</b></summary>

1. เปิด ABP Settings → **Advanced** → **Filter lists**
2. กด **Add a new filter list**
3. วาง Raw URL → กด **Add a filter list**
</details>

## 🌐 เว็บที่รองรับ

ปัจจุบันบล็อกโฆษณาให้ **149 โดเมน** (อัปเดตล่าสุด 2026-12-31) — ดูรายชื่อทั้งหมดพร้อมหมวดหมู่ได้ที่ **[SITES.md](SITES.md)**

| หมวด | จำนวน |
|---|---:|
| 🎬 หนัง & ซีรีส์ | 22 |
| 📺 อนิเมะ | 21 |
| 📚 มังงะ & โดจิน | 48 |
| 📰 ข่าว & ทีวี | 7 |
| 🔞 ผู้ใหญ่ 18+ (AV / Hentai / เรื่องเล่า) | 32 |
| 🎮 เกม & ROM | 19 |
| **รวม** | **149** |

> บางเว็บในลิสต์มีเนื้อหา 18+ และโดเมนบางส่วนอาจมีประเด็นด้านลิขสิทธิ์ — โปรดใช้วิจารณญาณในการเข้าชม

## 📦 กฎในลิสต์

| Type | Count | What it does |
|---|---:|---|
| Network | 223 | บล็อกวิดีโอโฆษณา/VAST, ป้ายและภาพโฆษณา, สคริปต์โฆษณา, ป๊อปอัป และลิงก์ย่อ (รวม SupJav ทุก server + ad networks/player ad data ที่พบจาก audit 2026-12-23, 2026-12-25, 2026-12-28, 2026-12-29 และ 2026-12-31) |
| Site-specific cosmetic | 144 | ซ่อนแบนเนอร์ แถบลอย ป๊อปอัป และคุกกี้บน 145 โดเมน (รวม `:style()` เปิด content player ของ jav037) |
| Player-host & scriptlet rules | 19 | ซ่อนโฆษณา/ป๊อปอัปใน player iframe 9 hosts + `+js` 11 รายการ (`nowoif`, `set-constant`) |
| Generic + exception | 2 | `##div.ads` และข้อยกเว้นสำหรับ MediaFire |
| **Total** | **388** | **ครอบคลุม 149 โดเมน + 9 player hosts** |

## 🐞 แจ้งปัญหา / ขอเพิ่มเว็บ

| เรื่อง | ลิงก์ |
|---|---|
| พบโฆษณาที่ยังไม่ถูกบล็อก หรือเว็บแสดงผลผิดปกติ | [Report ad / broken page](https://github.com/dzkkt/my-ads-filter/issues/new?template=report-ad.yml) |
| ต้องการให้เพิ่มเว็บไซต์ใหม่ | [Request a site](https://github.com/dzkkt/my-ads-filter/issues/new?template=request-site.yml) |

ควรแนบ: URL หน้าเว็บ, ชื่อ ad blocker, ประเภทโฆษณา และภาพหน้าจอ (ถ้ามี)

## 📌 หมายเหตุ

- **แนะนำ uBlock Origin** — รองรับกฎขั้นสูงครบที่สุด (รวม `$redirect=noop-1s.mp4`, `+js(nowoif)`, `+js(set-constant, ...)` และ `:style()` ของ jav037); AdGuard รองรับกฎส่วนใหญ่; Brave Shields และ Adblock Plus อาจข้ามกฎ `$redirect`/scriptlet ทำให้ video-ad หรือ anti-adblock ของ SupJav บางตัวทำงานไม่ครบ
- ใช้ร่วมกับ EasyList / uBO filters ได้ตามปกติ
- กฎเฉพาะเว็บอาจล้าสมัยเมื่อเว็บเปลี่ยนโครงสร้าง — แจ้งผ่าน Issue ได้
- repo นี้มีเฉพาะไฟล์ตัวกรอง ไม่มีสคริปต์หรือโปรแกรมให้รัน

## 📄 License

[MIT](LICENSE) © 2026 dzkkt
