<div align="center">
  <img src="assets/revo-logo-256.png" alt="REVO logo" width="96" />
  <h1>REVO for Android</h1>
  <p><strong>v2.4.0</strong> &nbsp;·&nbsp; Android 7.0+ &nbsp;·&nbsp; ARM64 &amp; x86_64</p>
  <p><strong><a href="https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0.apk">Download APK</a></strong> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/SHA256SUMS.txt">SHA-256</a> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-android/releases">Releases</a></p>
  <p><a href="README.fa.md">راهنمای فارسی</a> &nbsp;·&nbsp; <a href="RELEASE-NOTES-2.4.0.md">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-windows">Windows</a></p>
</div>

Import a link, file or QR image, compare server delays and connect from the home screen. Choose VPN mode for device traffic or point individual apps at the local proxy.

<p align="center">
  <a href="screenshots/2.4.0/home-en.png"><img src="screenshots/2.4.0/home-en.png" alt="Home screen with a sample Soar profile" width="29%" /></a>
  <a href="screenshots/2.4.0/servers-en.png"><img src="screenshots/2.4.0/servers-en.png" alt="Saved servers, favourites and delay tests" width="29%" /></a>
  <a href="screenshots/2.4.0/advanced-en.png"><img src="screenshots/2.4.0/advanced-en.png" alt="Advanced options including Aether and Proxy Chain" width="29%" /></a>
</p>

## Install on Android

1. Download [`REVO-2.4.0.apk`](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0.apk) on an ARM64 or x86_64 device running Android 7.0 or newer. **For Aether, use Android 10 or newer.** The bundled core targets API 29 and has not been verified on Android 7–9.
2. Compare the APK's SHA-256 with its entry in [SHA256SUMS.txt](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/SHA256SUMS.txt). Open the APK and follow the Android installation prompt.
3. On the first connection in VPN mode, Android asks for permission to create a VPN. Local proxy mode only affects apps you configure to use it.

**Updating an existing installation** · Back up important profiles first. Install the signed APK over the existing app. Android requires a matching signing key. Uninstalling removes local app data.

<details>
<summary>Package ID and signing certificate</summary>

Package `com.revo.android` · version code `24000`. The signing certificate matches the one published for 2.1.10. This SHA-256 fingerprint identifies the signing certificate. The APK file has a separate checksum for each release.

`D0:02:63:5D:3C:37:73:17:14:FE:3B:9F:1C:C9:69:49:29:21:DD:77:84:F7:01:D5:3E:EF:FA:D4:FE:71:A5:99`

</details>

## Connect your first server

1. In **Servers**, tap **+**, paste a link, choose a file or select a QR image, then tap **Import**. To subscribe to a provider’s list, open **Subscriptions** and add the subscription URL there.
2. Select a saved server. Open **Connect**, choose the connection mode and press **Connect**.
3. Choose **Real delay**. In 2.4.0, the home screen and **Servers** use the same result for the active connection. An earlier failure cannot replace a successful measurement from this session.

The screenshots use a local demo profile. Your server list and connection results will be different.

## Add a server manually

Open **Add server → Advanced** and pick a protocol.

- **Xray** includes VLESS, VMess, Trojan, Shadowsocks, WireGuard and JSON. In **Xray → Xray JSON**, choose **Add from file**. The editor accepts UTF-8 and UTF-16 with a byte order mark. Cancelling keeps the text you already entered.
- **Aether** accepts an `aether://` link or a manual profile. Find exit countries by their English or Persian names or by country code. Select several to limit exits, switch to exclude mode to avoid them, or clear the list for automatic selection.
- **DNS tunnels** have separate entries for MasterDNS, CottenDNS, Soar and CottenMax. Use the domain, resolver addresses and any required key from your provider.
- **SOCKS5 and HTTP CONNECT** can be saved as servers with optional authentication. Plain HTTP can expose credentials on the network.
- **Firefox VPN** has its own setup screen. Access depends on the provider and your account.

<p align="center">
  <a href="screenshots/2.4.0/dns-en.png"><img src="screenshots/2.4.0/dns-en.png" alt="Four separate DNS tunnel entries" width="35%" /></a>
  <a href="screenshots/2.4.0/json-en.png"><img src="screenshots/2.4.0/json-en.png" alt="Add from file inside the Xray JSON editor" width="35%" /></a>
</p>

## Set up a two-hop connection

Save two compatible servers first. Open **Add server → Advanced → Proxy Chain**, choose the entry server and a different exit server, then save. Select the chain in **Servers**. DNS tunnels and Firefox VPN can only be the entry. Test each hop separately if the chain fails.

## Send Iranian sites directly

Open **Settings → Advanced settings → Routing rules → Built-in routing** and select **Direct Iran**. Leave **Domain resolution** on **Automatic**. Local addresses, `.ir` domains and destinations matching the bundled Iranian domain or IP lists use the direct route. Other traffic follows your server unless a higher-priority rule applies.

Add exceptions under **Custom rules**. Enable **Custom rules first** to give them priority. Choose **Save as profile** to reuse the configuration. Tap **Save advanced settings** and reconnect.

> A direct connection exposes your regular public IP to the destination. Matching depends on the available domain and IP lists.

## If a test fails

- Check the server, subscription expiry, test destination and timeout. Reconnect after editing an active server or either hop of a chain.
- For Soar, confirm the domain and public key. Try one known resolver with automatic selection disabled and use a transport supported by your server. DNS Changer uses the Android VPN slot for DNS requests and leaves other traffic on its usual route.
- When [reporting an issue](https://github.com/TANKDEMPS3Y/REVO-for-android/issues), include your OS and app versions and the steps to reproduce it. Remove account details, subscription links, keys, server addresses and credentials from screenshots and logs.

---

REVO is closed-source. This repository hosts documentation, screenshots and [binary releases](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/tag/v2.4.0). Independent components retain their own licenses. See [third-party notices and source downloads](THIRD-PARTY.md).
