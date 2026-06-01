### 🇺🇸 English Description

**ChatriVPN - Advanced Xray Android Client with Native SNI Spoofing**

ChatriVPN is a modern, high-performance Android VPN client built to bypass Deep Packet Inspection (DPI) and strict network firewalls. Powered by the official `xray-core`, it seamlessly supports advanced proxy protocols like VLESS, Trojan, and VMess. 

What sets ChatriVPN apart is its integrated **Native SNI Spoofing**. Instead of relying on standard routing, ChatriVPN intercepts traffic via a built-in `tun2socks` engine and injects Fake SNI and fragmented packets directly into the TLS handshake. This allows users to mask their true destination domain (e.g., bypassing restrictions by spoofing a whitelisted domain) without breaking modern CDN rules like Cloudflare's strict domain fronting protections. 

**Key Features:**
* 🚀 **Xray-Core Integration:** Full support for VLESS, Trojan, VMess, XTLS, and Reality.
* 🛡️ **Native SNI Spoofing:** Built-in daemon to fragment and spoof TLS Client Hello packets.
* ⚡ **Tun2Socks Routing:** Captures all device traffic efficiently via Android's `VpnService` without requiring root access.
* 🎨 **Modern Jetpack Compose UI:** A beautiful, responsive, and classy Material 3 design.
* 📊 **Built-in Ping & Latency Checks:** Real-time ICMP and TCP pinging for your SNI profiles and VPN servers.

---

### 🇮🇷 Farsi Description (فارسی)

**چتری‌وی‌پی‌ان (ChatriVPN) - کلاینت پیشرفته Xray برای اندروید با قابلیت SNI Spoofing بومی**

چتری‌وی‌پی‌ان یک کلاینت مدرن و پرقدرت اندرویدی است که به طور ویژه برای دور زدن سیستم‌های فیلترینگ پیشرفته (DPI) و فایروال‌های سخت‌گیرانه طراحی شده است. این اپلیکیشن با بهره‌گیری از هسته رسمی `xray-core`، از پروتکل‌های پروکسی پیشرفته مانند VLESS، Trojan و VMess پشتیبانی می‌کند.

ویژگی متمایزکننده ChatriVPN، برخورداری از سیستم **اسپوفینگ بومی (Native SNI Spoofing)** است. این برنامه به جای استفاده از روش‌های مسیریابی معمولی، ترافیک را از طریق موتور `tun2socks` دریافت کرده و بسته‌های جعلی SNI را مستقیماً در مرحله TLS Handshake تزریق می‌کند. این قابلیت به کاربران اجازه می‌دهد تا مقصد واقعی خود را پشت دامنه‌های مجاز (Whitelisted) پنهان کنند، بدون اینکه با محدودیت‌های سخت‌گیرانه CDNهایی مانند کلودفلر (Cloudflare) مواجه شوند.

**ویژگی‌های کلیدی:**
* 🚀 **پشتیبانی کامل از Xray-Core:** سازگار با VLESS، Trojan، VMess، XTLS و Reality.
* 🛡️ **دور زدن فیلترینگ با SNI Spoofing:** دارای دیمون اختصاصی برای قطعه‌قطعه کردن (Fragment) و جعل بسته‌های TLS.
* ⚡ **مسیریابی هوشمند با Tun2Socks:** دریافت و هدایت کل ترافیک دستگاه با استفاده از `VpnService` اندروید (بدون نیاز به روت).
* 🎨 **رابط کاربری مدرن:** طراحی چشم‌نواز و روان بر پایه Jetpack Compose و Material 3.
* 📊 **تست پینگ و تاخیر داخلی:** بررسی لحظه‌ای وضعیت پینگ (ICMP و TCP) برای سرورها و پروفایل‌های SNI.
