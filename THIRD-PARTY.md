# Third-party software · REVO for Android 2.4.0

[English guide](README.md) · [راهنمای فارسی](README.fa.md) · [Component sources](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0-Component-Sources.zip) · [SHA-256](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/SHA256SUMS.txt)

REVO is closed-source. The independent components below retain their own licenses. Names and trademarks belong to their respective owners. Listing a component does not imply endorsement.

## Components

- **Xray** `26.12.22` · [Mozilla Public License 2.0](third-party/Xray-MPL-2.0.txt)
- **MasterDNS** `2026.11.18.210322-7198b45` and **CottenDNS / CottenMax** `2026.11.04.181141-ac8e86e` · [MIT licenses and attributions](third-party/DNS-CLIENT-NOTICES.txt)
- **Soar** `0.2.6` · [Apache 2.0 and notices](third-party/DNS-CLIENT-NOTICES.txt)
- **Firefox VPN helper** · Arman revision `dd90ff99e4e2` with changes · [GPL v3 and modifications](third-party/FIREFOX-VPN-NOTICES.txt). The modified helper source and build script are in `sources/Arman-GPL-3.0-source.zip` inside the component download.
- **Noto Sans Arabic** · [SIL Open Font License](third-party/NotoSansArabic.OFL.txt)


## Aether and companion programs

Choose the notices for your architecture. Some dependency lists differ between ARM64 and x86_64. The source package includes the full revision identifiers in `BUILD-INFO.json`.

| Component | Licenses and notices |
| --- | --- |
| Aether 2.5.4 | AGPL v3 · [ARM64](third-party/aether/android-arm64-v8a/aether-LICENSE.txt) · [x86_64](third-party/aether/android-x86_64/aether-LICENSE.txt)<br>Notices · [ARM64](third-party/aether/android-arm64-v8a/THIRD-PARTY-NOTICES.txt) · [x86_64](third-party/aether/android-x86_64/THIRD-PARTY-NOTICES.txt) |
| Psiphon tunnel core · `83aa73b` | GPL v3 · [ARM64](third-party/aether/android-arm64-v8a/psiphon-tunnel-core-LICENSE.txt) · [x86_64](third-party/aether/android-x86_64/psiphon-tunnel-core-LICENSE.txt)<br>Notices · [ARM64](third-party/aether/android-arm64-v8a/psiphon-tunnel-core-THIRD-PARTY-NOTICES.txt) · [x86_64](third-party/aether/android-x86_64/psiphon-tunnel-core-THIRD-PARTY-NOTICES.txt) |
| Lyrebird · `fc105a03c0e0` | License · [ARM64](third-party/aether/android-arm64-v8a/lyrebird-LICENSE.txt) · [x86_64](third-party/aether/android-x86_64/lyrebird-LICENSE.txt)<br>GPL v3 text · [ARM64](third-party/aether/android-arm64-v8a/lyrebird-LICENSE-GPL3.txt) · [x86_64](third-party/aether/android-x86_64/lyrebird-LICENSE-GPL3.txt)<br>Notices · [ARM64](third-party/aether/android-arm64-v8a/lyrebird-THIRD-PARTY-NOTICES.txt) · [x86_64](third-party/aether/android-x86_64/lyrebird-THIRD-PARTY-NOTICES.txt) |

## Source downloads

Download [`REVO-2.4.0-Component-Sources.zip`](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0-Component-Sources.zip) from the same release as the Android ARM64 and x86_64 package. Verify the ZIP using the [release checksum file](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/SHA256SUMS.txt) before extracting it. A second `SHA256SUMS.txt` inside the archive covers the extracted files.

The archive is shared by both platforms. It contains source archives for Xray, Aether, Psiphon, Lyrebird and the modified Arman helper, along with license notices, build instructions, the Android companion build script and build metadata. Some toolchains and dependencies must be obtained separately. The original license and notice files are preserved, including references to the versions in which individual components were introduced.

<div dir="rtl">

## مجوزها و دریافت سورس اجزای جانبی

سورس اختصاصی REVO عمومی نیست. هر جزء جانبی مجوز خود را دارد. اعلان‌های برخی وابستگی‌ها برای ARM64 و x86_64 متفاوت‌اند. در جدول، معماری دستگاه خودتان را انتخاب کنید.

[بستهٔ مشترک منابع جانبی](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0-Component-Sources.zip) شامل سورس Xray، Aether، Psiphon، Lyrebird و نسخهٔ تغییریافتهٔ ابزار Arman، متن مجوزها، شناسهٔ دقیق نسخه‌ها و راهنمای ساخت است. بعضی ابزارها و وابستگی‌ها را باید جداگانه تهیه کنید. برای نصب خود برنامه به این بسته نیازی ندارید.

هش فایل ZIP را با [فهرست هش‌های انتشار](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/SHA256SUMS.txt) بررسی کنید. فهرست هم‌نام داخل بسته برای کنترل فایل‌های استخراج‌شده است.

</div>
