![Saeed Taheri — IT, Linux and practical automation](assets/profile-header.svg)

**IT professional · Linux, networking & practical automation**

I work with Linux, Rust, Python, Kotlin, and OpenWrt to build focused desktop tools, Android apps, router utilities, and everyday automation — alongside AI-assisted troubleshooting and continued learning in web development.

**[Website](https://saeedt.ir/) · [Email](mailto:info@saeedt.ir) · [Portfolio source](https://github.com/saeedt20/saeedt20.github.io)**

> Available for freelance work in IT/Linux, AI automation, and web development, and for personal or open-source collaboration.

## Featured work

| Project | Latest | Platform | Stack |
| --- | --- | --- | --- |
| <img src="assets/roozlet-icon.svg" width="22" height="22" alt="">&nbsp;[**Roozlet**](https://github.com/saeedt20/Roozlet) | [`v0.5.3`](https://github.com/saeedt20/Roozlet/releases/latest) | Linux Mint / Xfce (X11) | `Rust` · `GTK 3` · `Cairo` |
| <img src="assets/tallydesklet-icon.svg" width="22" height="22" alt="">&nbsp;[**TallyDesklet**](https://github.com/saeedt20/TallyDesklet) | [`v0.5.0`](https://github.com/saeedt20/TallyDesklet/releases/latest) | Linux Mint / Ubuntu (Xfce, X11) | `Rust` · `GTK 3` · `Cairo` |
| <img src="assets/couchzap-icon.svg" width="22" height="22" alt="">&nbsp;[**CouchZap**](https://github.com/saeedt20/CouchZap) | [`v3.1.1`](https://github.com/saeedt20/CouchZap/releases/latest) | Android TV & phones (7.0+) | `Kotlin` · `Media3` |
| <img src="assets/ikevwrt-icon.svg" width="22" height="22" alt="">&nbsp;[**IkevWrt**](https://github.com/saeedt20/ikevwrt) | [`v1.14.2`](https://github.com/saeedt20/ikevwrt/releases/latest) | OpenWrt (Redmi AX6S) | `Shell` · `LuCI` · `strongSwan` |
| <img src="assets/opendsl-icon.svg" width="22" height="22" alt="">&nbsp;[**OpenDSL**](https://github.com/saeedt20/OpenDSL) | [`v1.0.0`](https://github.com/saeedt20/OpenDSL/releases/tag/v1.0.0) | ASUS DSL-N12E C1 | `Classic ASP` · `JS` · `C` |

### <img src="assets/roozlet-icon.svg" width="28" height="28" alt="Roozlet icon">&nbsp;[Roozlet](https://github.com/saeedt20/Roozlet)

A compact offline Persian (Shamsi) calendar widget and month planner for **Linux Mint / Xfce on X11**. Combines a tri-calendar desktop card, seasonal artwork, offline search, private local notes (`0600` SQLite), and opt-in reminders, with Persian (RTL) / English (LTR) layouts, independent digits, bundled Vazirmatn fonts, and verified Iranian occasions and public holidays for **1405**.

`Rust` · `GTK 3` · `Cairo` · `MIT` · `v0.5.3`

[Source & docs](https://github.com/saeedt20/Roozlet) · [Download .deb](https://github.com/saeedt20/Roozlet/releases/latest) · [فارسی](https://github.com/saeedt20/Roozlet/blob/main/README.fa.md)

<details>
<summary>View the desktop card and month calendar</summary>

<table>
  <tr>
    <th align="center">Desktop card (Autumn, Persian dark)</th>
    <th align="center">Month calendar (Persian dark)</th>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/roozlet-card-fa-dark.png" width="320" alt="Roozlet Rust autumn desktop card in Persian dark theme"></td>
    <td align="center" valign="top"><img src="assets/roozlet-calendar-fa-dark.png" width="520" alt="Roozlet Rust month calendar in Persian dark theme"></td>
  </tr>
</table>

_Rust GTK interface rendered on virtual X11. Official occasion and Iranian Hijri coverage is limited to 1405. CLI/package name remains `rooz`._

</details>

### <img src="assets/tallydesklet-icon.svg" width="28" height="28" alt="TallyDesklet icon">&nbsp;[TallyDesklet](https://github.com/saeedt20/TallyDesklet)

A compact Linux system monitor for **Linux Mint 22.3 / Ubuntu 24.04 (Xfce on X11)** bringing CPU, RAM, filesystem capacity, separate upload/download rates with 60-second graphs, and observed daily/weekly data usage into one card. Includes six themes, Normal and Compact layouts, Persian (RTL) / English (LTR) support, and an optional Xfce panel meter. Measurements stay local with no accounts or telemetry.

`Rust` · `GTK 3` · `Cairo` · `MIT` · `v0.5.0`

[Source & docs](https://github.com/saeedt20/TallyDesklet) · [Download .deb](https://github.com/saeedt20/TallyDesklet/releases/latest) · [فارسی](https://github.com/saeedt20/TallyDesklet/blob/main/README.fa.md)

<details>
<summary>View the interface</summary>

<p><img src="assets/tallydesklet-dark.png" width="320" alt="TallyDesklet Rust dark interface showing fixed example data"></p>

_Native GTK interface rendered with fixed example data._

</details>

### <img src="assets/couchzap-icon.svg" width="28" height="28" alt="CouchZap icon">&nbsp;[CouchZap](https://github.com/saeedt20/CouchZap)

A lightweight, remote-friendly IPTV player for **Android TV boxes and phones** (Android 7.0+). Import local or HTTP(S) playlists (M3U/M3U8/TXT) or opt into public directories (`iptv-org` / `Free-TV`), with XMLTV programme guides, six languages including Persian and Arabic RTL, phone rotation controls, and no accounts or ads. Uses your own authorized sources; no streams or subscriptions are bundled.

`Kotlin` · `Android` · `Media3` · `MIT` · `v3.1.1`

[Source & docs](https://github.com/saeedt20/CouchZap) · [Download APK](https://github.com/saeedt20/CouchZap/releases/latest) · [Report an issue](https://github.com/saeedt20/CouchZap/issues)

<details>
<summary>View the TV welcome screen</summary>

<p><img src="assets/couchzap-tv-welcome.png" width="480" alt="CouchZap native Android TV welcome screen with example content"></p>

_Native Android TV welcome capture with example content; no live channel data._

</details>

### <img src="assets/ikevwrt-icon.svg" width="28" height="28" alt="IkevWrt icon">&nbsp;[IkevWrt](https://github.com/saeedt20/ikevwrt)

Outbound **IKEv2 VPN and policy routing** for **OpenWrt** through an English-only LuCI interface _(maintained fork of [dreamboxone/ikev2-openwrt](https://github.com/dreamboxone/ikev2-openwrt))_. Supports Windscribe and custom IKEv2 gateways, Split or Global-except-Iran routing via bundled Iranian lists, FakeIP reliable mode (`sing-box` + `nftables`), decoupled Tunnel DoH, per-device rules, and fail-closed leak protection. Tested only on **Xiaomi Redmi Router AX6S (OpenWrt 25.12.7)**.

`Shell` · `OpenWrt` · `LuCI` · `strongSwan` · `sing-box` · `MIT + GPL data` · `v1.14.2`

[Source & docs](https://github.com/saeedt20/ikevwrt) · [Signed APK](https://github.com/saeedt20/ikevwrt/releases/latest) · [Privacy review](https://github.com/saeedt20/ikevwrt/blob/main/docs/PRIVACY.md)

<details>
<summary>View the LuCI status widget</summary>

<p><img src="assets/ikevwrt-status-demo.jpg" width="600" alt="IkevWrt LuCI status widget rendered with synthetic demo data"></p>

_Rendered directly from the LuCI view using synthetic demo data; no live router information._

</details>

### <img src="assets/opendsl-icon.svg" width="28" height="28" alt="OpenDSL icon">&nbsp;[OpenDSL](https://github.com/saeedt20/OpenDSL)

Independent community firmware and a responsive local graphite web UI for the **ASUS DSL-N12E C1**, based on vendor `1.1.2.3_743`. Adds a visual Network Map and redesigned local settings — checked across **87 documents × 4 widths (348 renders)** — while preserving the native kernel, DSL, and networking stack. Not ASUS-signed or OpenWrt.

`Classic ASP` · `JavaScript` · `C` · `GPL-2.0-or-later` · `v1.0.0`

[Source & docs](https://github.com/saeedt20/OpenDSL) · [Firmware release](https://github.com/saeedt20/OpenDSL/releases/tag/v1.0.0) · [Privacy audit](https://github.com/saeedt20/OpenDSL/blob/main/docs/PRIVACY.md)

<details>
<summary>View the Network Map interface</summary>

<p><img src="assets/opendsl-network-map.png" width="560" alt="OpenDSL Network Map UI rendered with synthetic LAN devices and example MAC addresses"></p>

_Synthetic host fixture with example LAN devices and locally administered MAC addresses; no live network data._

</details>

### More projects

| Project | What it does |
| --- | --- |
| **[GeminiShop](https://t.me/GeminiRedeemBot)** | Brings trusted subscription and digital-key sellers together in a curated marketplace. |
| **[NumberFlare](https://t.me/NumberFlareBot)** | A virtual-number storefront with cryptocurrency and credit-card payments. |
| **[Personal website](https://saeedt.ir/)** | My portfolio, background, and projects in Persian and English ([source](https://github.com/saeedt20/saeedt20.github.io)). |

## What I work on

- **Linux & systems:** troubleshooting, system log analysis, networking, OpenWrt policy routing, and security issues.
- **Desktop & Android apps:** native **Rust / GTK 3** desktop tools and **Kotlin / Media3** apps for TV boxes and phones.
- **Router & embedded interfaces:** local-first OpenWrt LuCI packages and responsive community firmware interfaces.
- **Agents & automation:** Telegram agents, email replies, scheduled GitHub tasks, cron jobs, and website support.
- **Python & the web:** practical utilities and workflow automation, alongside continued learning in web development.

I use Codex and Claude in my troubleshooting workflow and investigate system logs when a suggested fix falls short. I follow AI developments and explore tools such as Hermes and 9router.

## Background

- Around **8 years with Linux**; currently **Linux Mint 22.3 / Xfce**.
- **15 years exploring technology**, with a background in IT, systems, and networking.
- **Bachelor’s degree in Computer Software**.
- I value continuous learning, **privacy**, and **open source**. All previews on this page use example or synthetic data, and the listed tools run locally without accounts or telemetry.

<details>
<summary>فارسی / معرفی کوتاه</summary>

<div dir="rtl">

سعید طاهری هستم؛ با پیشینه‌ای در فناوری اطلاعات، شبکه و امنیت و حدود ۸ سال تجربهٔ لینوکس. با Rust، پایتون، Kotlin، عامل‌های هوش مصنوعی و اتوماسیون کار می‌کنم و یادگیری توسعهٔ وب را ادامه می‌دهم. برای پروژه‌های فریلنس و همکاری شخصی و متن‌باز آماده‌ام.

پروژه‌های عمومی اخیرم:

- **[Roozlet (روزلت)](https://github.com/saeedt20/Roozlet)** (`v0.5.3` · Rust/GTK 3): تقویم فارسی آفلاین و برنامه‌ریز ماهانه برای لینوکس (Xfce روی X11) با مناسبت‌های رسمی و تعطیلات ۱۴۰۵، یادداشت خصوصی و یادآور اختیاری.
- **[TallyDesklet (تالی‌دسکلت)](https://github.com/saeedt20/TallyDesklet)** (`v0.5.0` · Rust/GTK 3): پایشگر سبک سیستم برای نمایش CPU، حافظه، دیسک، سرعت شبکه و مصرف روزانه و هفتگی با نشانگر اختیاری پنل Xfce.
- **[CouchZap](https://github.com/saeedt20/CouchZap)** (`v3.1.1` · Kotlin/Media3): پخش‌کنندهٔ IPTV سبک برای تلویزیون و گوشی اندرویدی با پشتیبانی از فهرست پخش خود کاربر و رابط فارسی/عربی RTL.
- **[IkevWrt](https://github.com/saeedt20/ikevwrt)** (`v1.14.2` · OpenWrt/LuCI): مدیر VPN از نوع IKEv2 و مسیریابی مبتنی بر سیاست برای OpenWrt (آزمایش‌شده روی Redmi AX6S).
- **[OpenDSL](https://github.com/saeedt20/OpenDSL)** (`v1.0.0` · GPL-2.0): فریمور مستقل و رابط وب مدرن و واکنش‌گرا برای مودم ASUS DSL-N12E C1.

[وب‌سایت](https://saeedt.ir/) · [ایمیل](mailto:info@saeedt.ir) · [کد منبع وب‌سایت](https://github.com/saeedt20/saeedt20.github.io)

</div>

</details>
