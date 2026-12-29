<div align="center">

<img src="assets/revo-logo-256.png" alt="REVO logo" width="112">

<h1 dir="ltr">REVO for Android</h1>

**2.4.0**

A complete guide to REVO for Android, from installation and your first connection to DNS, routing, Aether and proxy chains.

[Download 2.4.0](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/download/v2.4.0/REVO-2.4.0.apk) · [All releases](https://github.com/TANKDEMPS3Y/REVO-for-android/releases) · [فارسی](README.fa.md) · [REVO for Windows](https://github.com/TANKDEMPS3Y/REVO-for-windows)

</div>

This public repository contains documentation, screenshots and release downloads for the closed-source REVO application. Independent components are covered by the [third-party notices](THIRD-PARTY.md).

<p align="center">
<a href="screenshots/2.4.0/home-en.png"><img src="screenshots/2.4.0/home-en.png" alt="REVO for Android home screen" width="30%"></a>
<a href="screenshots/2.4.0/servers-en.png"><img src="screenshots/2.4.0/servers-en.png" alt="Server list" width="30%"></a>
<a href="screenshots/2.4.0/advanced-en.png"><img src="screenshots/2.4.0/advanced-en.png" alt="Advanced server creation" width="30%"></a>
</p>

*Home, server list and advanced server creation. Open any screenshot to view it at full size.*

> Screenshots use local demonstration profiles. Their names, countries and connection states are examples and do not guarantee the behaviour of your service.

## Find your way through this guide

New to REVO? Read installation, your first connection and connection modes in order. Use the index below when you are ready for a specific feature.

### Start here

- [Meet REVO](#overview)
- [Requirements and compatibility](#requirements)
- [Download and installation](#installation)
- [Your first connection](#quick-start)
- [Everyday use and connection tests](#everyday)
- [Choose a connection mode](#modes)
- [Add and organize servers](#imports)

### Profiles and connection features

- [Manage subscriptions](#subscriptions)
- [Manual profiles and complete Xray JSON](#protocols)
- [Aether and country selection](#aether)
- [MasterDNS, CottenDNS, Soar and CottenMax](#dns-tunnels)
- [SOCKS5, HTTP CONNECT and Firefox VPN](#proxies)
- [Build a two-hop proxy chain](#chain)
- [DNS settings and resolver behaviour](#dns)

### Routing and advanced settings

- [Routing presets and Direct Iran](#routing)
- [Custom rules and saved routing profiles](#routing-detail)
- [Use several local proxies](#multi)
- [Advanced network settings and LAN sharing](#network)
- [CPU, memory, battery and data use](#performance)
- [Privacy, credentials and trust](#privacy)

### Help and reference

- [Troubleshooting step by step](#troubleshooting)
- [Frequently asked questions](#faq)
- [Updating and preserving your setup](#updates)
- [Version and component reference](#reference)
- [Glossary](#glossary)
- [Get help and report an issue](#support)


<a name="overview"></a>

## 1. Meet REVO

REVO brings server profiles, subscriptions, local proxies, connection testing and routing into one application. It provides a graphical way to use Xray profiles, Aether, supported DNS tunnels, authenticated proxies and Firefox VPN profiles. You can start with one link and keep the more detailed settings for later.

**A server profile is the information REVO needs to connect.** It can contain an address, a port, a protocol, authentication and transport settings. A subscription is a link that supplies a managed list of profiles. A working profile or the access required by its provider is still needed. Installing REVO alone does not create a paid account, a private server or a guaranteed route to the internet.

### What you can do

- Import a configuration, keep several servers and choose the one you want to use.
- Maintain subscription lists and mark frequently used servers as favourites.
- Compare real-delay measurements and check the current connection.
- Choose a connection mode that suits your applications.
- Create manual Xray, Aether, SOCKS5, HTTP CONNECT and supported DNS tunnel profiles.
- Send selected destinations directly, through the proxy or to a blocking rule.
- Save routing profiles, create a two-hop chain or expose separate local proxy ports for several servers.
- Work in English or Persian with platform-specific settings.

**A good first setup** uses one trusted profile, the default routing settings and a single connection test. After it works, add subscriptions, exceptions and advanced features one at a time.

<a name="requirements"></a>

## 2. Requirements and compatibility

| Item | Requirement or useful preparation |
| --- | --- |
| Operating system | Android 7.0 or newer |
| Packaged architectures | ARM64 and x86_64 |
| Aether | Android 10 or newer is recommended. The bundled Aether core targets API 29 and has not been verified on Android 7–9. |
| Installation | Allow APK installation for the app you use to open the download, if Android asks. |
| Connection information | A supported server profile, subscription or required provider account |
| VPN mode | Android permission to create a VPN connection |

This APK does not include 32-bit ARM or 32-bit x86 native binaries. A device’s Android version alone does not establish CPU compatibility. A 64-bit-capable processor can also run a 32-bit-only system, so check the device’s supported application ABI if installation is rejected.

<a name="installation"></a>

## 3. Download and installation

1. Open the [2.4.0 release](https://github.com/TANKDEMPS3Y/REVO-for-android/releases/tag/v2.4.0) and download **REVO-2.4.0.apk**.
2. Compare the APK’s SHA-256 with its entry in **SHA256SUMS.txt** from the same release.
3. Open the APK. If requested, allow installation from the application you are using to open it.
4. Follow Android’s installation prompt and launch REVO.
5. When you first connect in VPN mode, review and accept Android’s VPN permission prompt if you want to establish that connection.

You can compare the file checksum with a trusted local checksum tool. If the APK is on a Windows computer, the following PowerShell command displays its SHA-256.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\REVO-2.4.0.apk'
```

### Package identity

| Item | Value |
| --- | --- |
| Application ID | `com.revo.android` |
| Display version | `2.4.0` |
| Version code | `24000` |

<details>
<summary>Signing certificate fingerprint</summary>

This SHA-256 fingerprint identifies the APK signing certificate. The certificate matches the one published for the earlier 2.1.10 release. The APK file itself has a different checksum for each release.

```text
D0:02:63:5D:3C:37:73:17:14:FE:3B:9F:1C:C9:69:49:29:21:DD:77:84:F7:01:D5:3E:EF:FA:D4:FE:71:A5:99
```

</details>

For an update, preserve important profiles and install the signed APK over the existing app. Android requires a matching signing key. Uninstalling first removes local app data. Read the update section if Android reports a package conflict.

GitHub’s automatic **Source code** archives contain public repository files. The **APK** is the installable Android application. The component-source ZIP has the separate purpose described in the third-party notices.

<a name="quick-start"></a>

## 4. Your first connection

For the first connection, use one trusted profile and keep advanced options at their defaults.

1. **Import a profile.** Open **Servers**, tap **+**, paste a supported link, choose a file or select a QR image, then tap **Import**. Put subscription URLs in **Subscriptions** and update the list there.
2. **Select the entry.** Choose the imported server in **Servers**.
3. **Choose a mode.** Use **VPN** mode when you want Android to route the selected applications through REVO. Local proxy mode is available for explicitly configured applications.
4. **Connect.** Open the connection screen, press **Connect** and accept the Android VPN permission if requested.
5. **Verify.** Try a small page in an application covered by the VPN selection. Use **Real delay** for the current path.
6. **Disconnect.** Use the in-app control or the available notification action when finished.

If one application uses the ordinary network unexpectedly, check **Split Tunneling** and the active mode before editing the server. If a second VPN is already active, Android can replace its VPN session when REVO starts.

<a name="everyday"></a>

## 5. Everyday use and connection tests

### Find and select a server

Use the server list to choose the profile for your next connection. A descriptive name helps you distinguish similar entries. Search and favourites are useful when a subscription contains many profiles. Selecting an entry and starting a connection are separate actions, so check the name shown on the connection screen.

When replacing an active profile, reconnect so the running core receives the new settings. The same advice applies after changing a server that is used inside a saved chain. Keep a known working profile while trying a replacement.

### Understand the information on screen

| Information | How to read it |
| --- | --- |
| Selected server | The profile chosen in the interface. Check the active connection after switching. |
| Connected state | The app has started its connection path. Test the application or destination you actually need. |
| Real delay | The time taken by a request through the tested path to a test destination. |
| Upload and download speed | Recent transfer activity for the connection. An idle connection can show zero. |
| Session traffic | Accumulated transfer counters for the session where available. |

### Test with a purpose

Begin with one candidate server. If needed, test a small selection or use the available batch/best-server controls. A test creates network traffic. Repeating a full subscription test unnecessarily increases requests, bandwidth and work for the device. Compare results using the same network and test destination.

The home screen and server list share the real-delay result for the current active session. A measurement belongs to its server, route and test time. An old timeout is not proof that a newly established connection is unusable. Check a fresh result before changing a working configuration.

<a name="modes"></a>

## 6. Choose a connection mode

| Mode | Coverage and typical use · Important detail |
| --- | --- |
| VPN | Android routes the applications allowed by the split-tunnelling selection through the VPN interface. · Requires Android VPN permission. Routing rules still determine how covered destinations are handled. |
| Local proxy | An application connects to REVO’s local HTTP or SOCKS listener. · Only applications configured for that proxy use it. |

### Split tunnelling

Open **Settings → Split Tunneling** and choose how applications participate in VPN mode.

- **All applications** applies the VPN selection to all eligible applications.
- **Selected applications only** includes the applications you choose.
- **All except selected applications** excludes the selected applications.

Review the selection after adding an application or diagnosing a bypass. Per-app selection and destination routing both affect the final result. A selected application can still reach a destination directly if its traffic matches a direct routing rule.

### Local proxy

Connect REVO and configure the target app with `127.0.0.1` plus the corresponding local HTTP or SOCKS port. Apps that do not use that proxy keep their normal network behaviour. Use the currently displayed ports and avoid port conflicts.

### The Android VPN session

Android normally permits one active VPN service for a user/profile. Another VPN, firewall using the VPN API or DNS-only VPN can replace the active session. REVO’s DNS Changer also uses this mechanism. Review the mode that is actually active if a previous VPN stops.

<a name="imports"></a>

## 7. Add and organize servers

Open **Servers → +** for the import workflow. Paste supported text, use the file picker or select a QR image containing a supported link. Review the import result and choose the saved profile before connecting.

| What you received | Where to start |
| --- | --- |
| A supported share link | Paste it into the import screen. |
| A file containing supported profile data | Choose the file and import it. |
| A QR image | Select the image in the import workflow. |
| A complete Xray JSON file | Use Advanced → Xray → Xray JSON → Add from file. |
| An `aether://` link | Import the link and review the Aether profile. |
| A subscription URL | Add it under Subscriptions and update the list. |
| Manual server fields | Open Add server → Advanced and choose the matching family. |

Use a clear QR image with the full code visible. Treat the image as sensitive if it contains a profile or subscription token. When choosing a file, select the intended configuration and avoid unrelated backups containing private account data. A filename or extension does not guarantee that the content is compatible.

<a name="subscriptions"></a>

## 8. Manage subscriptions

A subscription lets a provider update a collection of profiles through one URL. Open **Subscriptions**, add a recognisable name and the subscription URL, then update that subscription. After the list is retrieved, choose a usable entry in **Servers**.

1. Copy the complete URL from a provider you trust.
2. Keep query parameters and tokens intact. They may identify your account.
3. Refresh when you need a changed list or when the provider asks you to.
4. Recheck the selected server after a list update. A provider can rename, remove or replace entries.
5. Keep any important personal configuration separately before making large changes.

If updating fails, confirm that the URL is still valid, your subscription has not expired and the subscription host is reachable on the current network. Some providers require an existing usable connection before their list can be downloaded. Avoid repeatedly refreshing a URL that returns the same error.

**Protect the entire subscription URL.** It can contain a reusable access token. Redact it in public screenshots, issue reports and logs. A QR code containing the URL needs the same care.

<a name="protocols"></a>

## 9. Manual profiles and complete Xray JSON

Open **Add server → Advanced** when you need to create a profile yourself. Start from the provider’s settings. A protocol name alone is not enough to reconstruct a working server configuration.

| Profile family | What it is used for · Information to prepare |
| --- | --- |
| Xray | VLESS, VMess, Trojan, Shadowsocks, WireGuard or a complete JSON configuration · Provider address, port, authentication and matching transport/security details |
| Aether | Aether connection modes and its conditional transport options · A valid share link or the settings for the intended mode |
| DNS tunnels | MasterDNS, CottenDNS, Soar and CottenMax · Matching tunnel type, domain, resolvers and any required secret or public key |
| SOCKS5 | An upstream SOCKS proxy saved as a server · Host, port and optional username/password |
| HTTP CONNECT | An upstream HTTP CONNECT proxy saved as a server · Host, port and optional username/password |
| Firefox VPN | Provider-backed account and exit-country workflow · Valid provider access and an available account |
| Proxy Chain | A saved route through two existing compatible servers · A different entry and exit profile |

### Manually configuring Xray

Fill the fields supplied for the selected protocol. Keep the server address, authentication, encryption/security mode and transport aligned. If the provider specifies a TLS name, fingerprint, path or other transport parameter, preserve it exactly. A hostname used for TLS and an IP address used to reach a server may serve different roles.

Avoid combining values from unrelated profiles. A successful TCP connection to a port does not establish that authentication or the application protocol is correct. When possible, import the provider’s complete share link before attempting a manual reconstruction.

### Importing a complete Xray JSON file

1. Open **Add server → Advanced → Xray → Xray JSON**.
2. Choose **Add from file** and select the configuration.
3. Review the content, give the profile a useful name and save it.
4. Select the saved profile and reconnect.

The JSON editor supports UTF-8 and UTF-16 files that include a byte order mark. Cancelling the file picker keeps text that was already in the editor. The file must contain valid JSON in a form supported by the bundled Xray core. A share-link list or subscription URL is a different input format.

Complete configurations can carry their own DNS, routing and outbound settings. Review their contents before importing them and check their interaction with global options. Keep the original file so you can restore it after experimentation.

<a href="screenshots/2.4.0/json-en.png"><img src="screenshots/2.4.0/json-en.png" alt="Importing a complete JSON configuration" width="340"></a>

*Importing a complete JSON configuration*

<a name="aether"></a>

## 10. Aether and country selection

Aether has its own profile editor under **Add server → Advanced → Aether**. You can import an `aether://` link or build a profile in the form. Available groups change with the selected protocol and transport, so a hidden option may belong to another mode.

### Start with a small configuration

1. Import a trusted Aether link or choose the intended protocol.
2. Leave endpoints empty when you want automatic endpoint selection.
3. Keep optional transport modifications at their defaults initially.
4. Save, connect and test a small request.
5. Change one setting at a time if your network needs a different path.

### Protocol and transport groups

The editor exposes WireGuard and MASQUE modes, the supported two-stage variants and WireGuard over MASQUE. MASQUE settings include the transport choices available for the selected mode, including HTTP/2 and HTTP/3. Fields for outer and inner endpoints appear for the relevant two-stage modes.

Additional groups cover IP version, DNS, endpoint scanning, performance, packet noise, QUIC opener, TLS fingerprint, HTTP/2 TLS fragmentation and ECH. These are mode-dependent controls. Enter values that match the intended service and current network. Enabling every switch can create an unusable combination or increase overhead.

### Exit-country selection

Search the country list using an English name, a Persian name or a country code. You can select several countries. **Only** limits the requested selection to those countries, while **Exclude** avoids the selected countries. Clear the selection for automatic choice.

An exit preference is subject to the availability and behaviour of the underlying service. It does not establish a guaranteed city, latency, residential address or IP reputation.

### Tor and Psiphon

Conditional groups provide Tor and Psiphon modes, bridge and relay settings, Psiphon region, tactics, bundled lists and CDN-related options. The available placement choices include before Aether, after Aether and an only mode. The editor validates supported combinations. When Tor and Psiphon are combined, the supported arrangement uses one before and one after Aether. Reverse mode uses HTTP/2 where required.

Leave custom bridges, CDN addresses, SNI, ECH resolvers and FinalMask JSON unchanged unless you know the required values. These fields can affect connectivity, data use and the parties involved in a connection. Test the basic profile again after substantial changes.

<a name="dns-tunnels"></a>

## 11. MasterDNS, CottenDNS, Soar and CottenMax

The DNS tunnel picker contains four independent entries. Choose the same family as your server.

| Entry | Setup focus |
| --- | --- |
| MasterDNS | Use the matching server domain, authentication and resolver configuration. |
| CottenDNS | Check the tunnel domain, resolver list and supported transport options. |
| Soar | Review the domain, any supplied server public key and the TCP mode supported by the server. |
| CottenMax | Use values intended for CottenMax and review resolver-selection behaviour. |

### Configure a tunnel

1. Obtain the tunnel domain and access information from the operator.
2. Open the correct DNS tunnel entry in **Add server → Advanced**.
3. Enter the domain without an unrelated web-page path.
4. Add the resolver addresses and the required authentication fields.
5. Select a transport or TCP mode compatible with that server.
6. Save the profile and test it on the network where you intend to use it.

Soar offers Automatic, UDP only, UDP + TCP and TCP only modes. A mode must be supported by both the network path and server. A resolver that handles ordinary DNS successfully may still restrict the query patterns or payloads a tunnel needs.

### Automatic resolver selection

Where offered, automatic selection can prefer working paths from your list and use public DNS fallbacks. If you need a controlled test or must restrict which resolvers are contacted, turn off automatic selection and test one known resolver. A resolver change can affect reliability, latency and the organisations that receive DNS traffic.

### A tunnel and DNS settings have separate jobs

A DNS tunnel is a server connection method. DNS resolution settings control how names become addresses. DNS Changer selects another DNS path for the system or VPN mechanism provided by the platform. Changing one does not automatically repair the others. For Soar problems, first check the chosen tunnel family, domain, supplied public key, resolver and TCP mode.

<a name="proxies"></a>

## 12. SOCKS5, HTTP CONNECT and Firefox VPN

### Save an upstream SOCKS5 or HTTP proxy

Open **Add server → Advanced** and choose **SOCKS5** or **HTTP CONNECT**. Enter the upstream host and port. If the operator requires authentication, add the username and password, save the profile and select it as a server.

The upstream address identifies the remote proxy. The local proxy address shown by REVO is the address your own application connects to. For a same-device application this is normally the loopback address `127.0.0.1` and the matching local port shown in settings. Use the HTTP port for an HTTP proxy setting and the SOCKS port for a SOCKS setting.

Proxy authentication does not by itself encrypt the transport to the proxy. Plain HTTP can reveal proxy credentials to the network. Use a trusted path and a service appropriate for the sensitivity of your traffic. Support for UDP depends on the entire route and selected protocol.

### Firefox VPN profiles

Use the dedicated Firefox VPN workflow to manage an account and available countries, then select a saved provider profile. Access depends on a valid account, the provider’s availability and the current network. Keep account and authentication details private.

The presence of a provider name or a bundled helper does not imply endorsement or include a provider subscription. When this profile is used in a two-hop chain, it can be the entry hop.

<a name="chain"></a>

## 13. Build a two-hop proxy chain

A two-hop chain connects through an entry server and then uses a second server as the exit. Save and test both profiles first.

```text
Your app → REVO → entry server → exit server → destination
```

1. Open **Add server → Advanced → Proxy Chain**.
2. Choose the **entry server** from your saved profiles.
3. Choose a different **exit server**. Search the lists if necessary.
4. Name and save the chain.
5. Select the chain in **Servers**, reconnect and test the final destination.

DNS tunnels and Firefox VPN are supported as entry-only choices. The picker limits exit choices accordingly. Chains use existing server profiles, so retain both underlying entries. After changing either profile, reconnect the chain.

Every hop must be reachable from the previous one. Test each profile alone before diagnosing the combined route, then check that the exit is reachable through the entry. UDP and transport compatibility remain dependent on the route. A chain can increase latency and resource use. It does not provide a universal anonymity guarantee.

<a name="dns"></a>

## 14. DNS settings and resolver behaviour

Open **Settings → Advanced settings** for the core’s Local DNS, Fake DNS and VPN DNS fields. These controls are separate from the DNS tunnel profiles and the dedicated DNS Changer screen.

| Feature | Role and limits |
| --- | --- |
| Local DNS | Lets Xray resolve names using the configured VPN DNS servers. Applies in VPN mode. |
| Fake DNS | Uses temporary addresses from `198.18.0.0/15` for internal name handling. Requires Local DNS and VPN mode. |
| VPN DNS | Resolver IP addresses used by the applicable VPN DNS configuration. |
| DNS strategy | Choices include `UseIP`, `UseIPv4` and `UseIPv6`. Match the available network. |
| DNS Changer | A separate DNS-focused use of Android’s VPN mechanism. Other traffic stays on its usual route. |

Fake DNS addresses are internal placeholders. They do not represent the public exit country. If you enable Fake DNS, keep Local DNS enabled and test applications that perform their own DNS handling. Full Xray configurations keep their own DNS rules.

### DNS Changer

Use the dedicated **DNS Changer** screen when you want its DNS-specific behaviour. It uses the Android VPN slot, so starting it can replace a different VPN session. Do not assume two independent VPN services are active together. A DNS-only configuration does not send all other application traffic through a remote proxy server.

DNS tunnel profiles remain dependent on DNS-over-TCP support in the relevant connection path. Turning off Local DNS does not remove the requirements of a DNS tunnel. Start diagnosis by identifying whether the failure belongs to name resolution, the DNS Changer mode or the tunnel server.

<a href="screenshots/2.4.0/dns-en.png"><img src="screenshots/2.4.0/dns-en.png" alt="Android DNS settings" width="340"></a>

*Android DNS settings*

<a name="routing"></a>

## 15. Routing presets and Direct Iran

Open **Settings → Advanced settings → Routing rules**. Routing remains part of Advanced settings. Begin with a built-in preset and add exceptions after testing it.

| Preset | Intended behaviour |
| --- | --- |
| Direct local addresses | Bypass local-address destinations. |
| Direct local and LAN | Use the wider local/LAN bypass preset. |
| Direct Iran | Bypass local addresses, .ir domains and bundled Iranian domain/IP list entries. |
| Block ads | Apply the bundled ad-blocking preset with list-dependent coverage. |
| Everything through the server | Use the server as the preset route for handled traffic. |

### Example setup for Iranian sites

1. Choose **Direct Iran** under Built-in routing.
2. Keep **Domain resolution** on **Automatic** for an initial test.
3. Review custom rules and the Custom rules first switch.
4. Save the configuration as a routing profile if you want to reuse it.
5. Tap **Save advanced settings**, then reconnect.
6. Test an intended direct destination and another destination that should use the server.

Local destinations, .ir domains and matches in the bundled Iranian lists use the direct route. Other handled traffic follows the server unless an earlier applicable rule changes it. List coverage and shared hosting can affect the match, so check exceptions with care.

> A direct route exposes your regular public IP to that destination. Per-app VPN exclusions can also keep traffic on the normal network path.

<a name="routing-detail"></a>

## 16. Custom rules and saved routing profiles

### How a custom rule is matched

Rules are evaluated from top to bottom. The first matching rule determines its action within the selected priority order. A rule with several populated condition fields requires all of those conditions to match. Keep rules narrow and give them descriptive names.

| Condition | Purpose |
| --- | --- |
| Domains | Match hostnames and supported domain patterns. |
| Destination IPs | Match a destination address or CIDR range. |
| Destination ports | Restrict a rule to a service port or supported port range. |
| Protocols | Match a recognised application protocol when available. |
| Network | Restrict to TCP or UDP as appropriate. |
| Source IPs | Match the client-side address seen by the core. |
| Source ports | Match the originating port seen by the core. |

The available actions are **Proxy**, **Direct** and **Block**. You can enable or disable rules, edit them, change their order and delete them. Up to **256 custom rules** and **32 saved routing profiles** are supported.

### Practical examples

These reserved example domains illustrate the fields. Replace them with destinations you actually intend to match.

| Goal | Example domain condition · Action |
| --- | --- |
| Use the server for one host | `full:service.example.org` · Proxy |
| Open an organisation domain directly | `domain:example.org` · Direct |
| Block one unwanted host | `full:ads.example.org` · Block |

To keep an exception above a broader preset, enable **Custom rules first** and place the specific rule before wider custom rules. A block rule can prevent pages or applications from working. Disable it temporarily when diagnosing a matching destination.

### Domain resolution for routing

| Choice | Behaviour |
| --- | --- |
| Automatic | Use the app’s choice for the selected routing setup. A sensible starting point. |
| `AsIs` | Keep the hostname for routing evaluation without resolving solely for an IP rule. |
| `IPIfNonMatch` | Resolve a name if the preceding domain-based evaluation has no match. |
| `IPOnDemand` | Resolve when an IP-based rule requires an address. |

Resolution strategy, domain sniffing, full JSON configurations and the information supplied by an application can affect which conditions are available. Use **Automatic** initially and test the actual destination after changing the strategy.

### Save reusable routing profiles

A routing profile stores the preset, custom-rule priority, domain resolution strategy and ordered rules. Save your working setup before experimenting. Loading a profile replaces the current routing configuration, so review the result before applying it. A saved routing profile controls destination handling. Server selection is managed separately.

Edits in this area belong to the Advanced settings draft. Finish with **Save advanced settings** and reconnect so the active configuration receives them. Save a known working routing profile before loading a different one.

<a name="multi"></a>

## 17. Use several local proxies

Open **Settings → Multi-proxy** to assign separate local SOCKS and HTTP ports to saved servers. Select up to **20 servers** and choose distinct, non-overlapping starting port ranges. Disconnect before changing the selections or ports.

1. Save and test the server profiles you need.
2. Enable Multi-proxy and select the intended entries.
3. Check the port numbers displayed for each entry.
4. Save the settings and reconnect.
5. Configure each application to use the local port for its chosen server.

The saved selection order determines port assignment. With example starting ports `21080` for SOCKS and `22080` for HTTP, the next entry uses `21081` and `22081`, provided the ports are available. All allocated ports must stay in the valid range and the ranges must not overlap.

**In VPN mode, VPN traffic uses the first selected server.** Other selected profiles are available through their own proxy ports. Applications need to target those ports to use those additional routes.

Only one Firefox VPN server per account can be active in the Android multi-proxy selection at a time. Additional profiles and helper processes can increase memory, processing and data use. A two-hop chain is configured separately when you want traffic to pass through two servers in sequence.

<a name="network"></a>

## 18. Advanced network settings and LAN sharing

### Local ports

In **Settings → Advanced settings**, choose two different local proxy ports between **1024 and 65535**. Multi-proxy uses its own port ranges. Check for overlap or an occupied port when a listener cannot start.

### IPv6 and MTU

Review IPv6 handling for the network and profile you use. The interface recommends MTU **1500** for most networks. If small requests work and large pages stall, lower MTU as a controlled test. Keep a record of the earlier value so you can restore it.

### Mux, sniffing and transport choices

Advanced settings include Mux, Mux concurrency, domain sniffing, UDP and TLS fingerprint choices. Mux needs compatible server behaviour. Sniffing can make domain information available for routing, while fingerprint settings affect supported TLS connections. These controls should match the selected protocol and the provider’s configuration.

### LAN sharing

**Android LAN sharing currently exposes the proxy without a password.** Enable it only on a trusted network where you accept that reachable devices may use the proxy. Check the device’s LAN address and the relevant port, and turn sharing off when finished.

Local proxy mode, per-app VPN exclusions, direct rules and LAN exposure all affect which traffic takes which route. Test the intended applications and devices after changing these options.

<a name="performance"></a>

## 19. CPU, memory, battery and data use

### Keep data use and background work under control

- Test a few useful servers. Avoid repeatedly checking a whole subscription.
- Refresh subscriptions when the list needs an update.
- Use one profile while diagnosing a problem. Add multi-proxy entries only when needed.
- Review **Show speed** and **Show traffic totals** when you do not need continuous displays.
- Choose the simplest working transport before adding additional helper-backed modes or a chain.

### Reconnection and notifications

Settings include **Automatic reconnect** and **Reconnect when the network changes**. Use network-change reconnection when switching between Wi-Fi and mobile data requires the tunnel to be rebuilt. Repeated retries on a broken configuration can create extra network activity, so correct the underlying problem.

The connection notification can show the ongoing session and a Disconnect action. Grant notification permission if Android requests it and you want that display. Haptic feedback and connection verification are separately configurable. A failed verification check reports a problem and does not automatically disconnect an otherwise running session.

If a device stops the connection in the background, review its battery/background restrictions and notification permission. Device manufacturers apply different background policies. Change only the permissions necessary for your intended use.

CPU, RAM, battery and data use depend on the active core, traffic, transport, device and number of active profiles. Aether helpers and chains can add work. No single percentage describes every device or configuration.

<a name="privacy"></a>

## 20. Privacy, credentials and trust

### Know the route you have chosen

- A **Direct** rule sends matching traffic through the normal network path. The destination can see your regular public IP.
- A **Proxy** rule uses the configured server path. Its protection depends on the chosen protocols, provider and destination encryption.
- A **Block** rule prevents the matched connection. Broad blocking can break essential application requests.
- A local proxy changes traffic only for applications that use it. Check the active mode before assuming device-wide coverage.
- DNS handling needs its own review. Selecting a country or receiving a low delay does not prove DNS privacy.

### Treat configurations as credentials

Share links, JSON files, subscription URLs, QR images, account tokens, private keys, passwords and diagnostic output can reveal access information. Import profiles from people or services you trust and inspect complete configurations when possible. Keep backups private. Remove sensitive values before sharing screenshots.

### Understand the trust involved

REVO is distributed as a closed-source application. This public repository hosts product documentation, screenshots, third-party notices and release downloads. The independent components retain their own licenses and applicable source-distribution obligations. See [THIRD-PARTY.md](THIRD-PARTY.md) for the component notices and source package.

No connection mode establishes a universal guarantee of anonymity, permanent availability, a particular speed or a particular provider’s acceptance of an exit IP. Assess the selected service and route for your needs.

<a name="troubleshooting"></a>

## 21. Troubleshooting step by step

### Work through the smallest reproducible case

1. Keep a copy of the original working profile.
2. Use one server, ordinary routing and a small test request.
3. Check the device clock, network access and provider/account validity.
4. Confirm that the correct server is selected and reconnect after edits.
5. Change one setting, test once and record the outcome.
6. Add routing exceptions, a chain or multiple proxies after the basic connection works.

| Symptom | Useful checks |
| --- | --- |
| A link cannot be imported | Check that it is complete, is a supported format and contains no added explanatory text. Put subscription URLs in Subscriptions. |
| Xray JSON is rejected | Check JSON syntax, file encoding and compatibility with the bundled core. Keep complete configuration files separate from lists of share links. |
| Connected, but a test times out | Test your real destination, confirm the test URL is reachable and review the timeout. A blocked test endpoint can affect the result. |
| Home and server-list results seem different | Run a fresh real-delay test for the active server and session. Reconnect after editing a profile. |
| Soar will not connect | Check tunnel family, domain, supplied public key, resolver and TCP mode. Try one resolver with automatic selection off. |
| Aether fails | Return to a basic imported profile, use automatic endpoints and remove recent optional changes. Check platform compatibility. |
| A chain fails | Test each hop alone, verify the order, then check exit reachability through the entry. |
| A site opens with the wrong route | Review the preset, rule order, Custom rules first, domain resolution and full-JSON settings. |
| A country choice is unavailable | Check the provider’s current exits and account access. Clear restrictive Aether selections for an automatic test. |
| Local proxy connection is refused | Confirm REVO is connected, the app uses the correct HTTP/SOCKS port and another program has not taken that port. |

Avoid posting complete diagnostic output before reviewing it for credentials, addresses and personal information.

### Android-specific checks

| Symptom | Next step |
| --- | --- |
| APK will not install | Check Android version, supported ABI, free storage and permission to install this APK. |
| Package conflict during an update | Confirm the existing package identity and signing certificate. Preserve data before considering removal. |
| VPN mode does not start | Review Android’s VPN permission and whether another VPN-based app is active. |
| Only some apps connect | Check split-tunnelling mode and selected applications. |
| Connection stops in the background | Review battery/background restrictions, notification permission and auto-reconnect settings. |
| Wi-Fi works but mobile data does not | Reconnect on the new network, check the selected profile and resolver, then compare transport behaviour. |
| Fake DNS seems ineffective | Confirm VPN mode and Local DNS, then review full JSON settings and application-specific DNS. |
| Aether fails on Android 7–9 | Use Android 10+ for the recommended Aether environment. This core has not been verified on 7–9. |
| Multi-proxy change is unavailable | Disconnect before changing servers or local port ranges. |
| Another VPN stops when DNS Changer starts | Review Android’s single active VPN session and the DNS-only mode you selected. |

For a shared Android proxy, remember that LAN exposure has no password in this version. Use a trusted network when testing it.

<a name="faq"></a>

## 22. Frequently asked questions

<details>
<summary>Do I need to understand every advanced option?</summary>

Start with a trusted share link and the quick-start steps. Manual transports, custom routing and multi-hop settings are useful when you have a specific requirement. Keep a working baseline before changing them.

</details>

<details>
<summary>Does REVO provide a server or a subscription?</summary>

The app manages supported connection profiles. Obtain the required profile or account access from your chosen provider. A protocol being available in the editor does not include a working remote service.

</details>

<details>
<summary>Is the lowest real-delay value always the best server?</summary>

Real delay measures one request path to one destination. Stability, throughput, packet loss, service limits and the destinations you use also matter. Compare a few suitable profiles on the same network.

</details>

<details>
<summary>Does Direct Iran cover every Iranian website?</summary>

It uses local destinations, .ir domains and the bundled domain/IP lists. Hosting arrangements and lists change, so coverage can be incomplete. Add a specific exception after verifying the intended destination. Direct traffic exposes your regular public IP to that destination.

</details>

<details>
<summary>Can DNS Changer replace a DNS tunnel profile?</summary>

Each feature has a separate role. DNS Changer changes DNS handling. A DNS tunnel profile establishes a connection using a matching tunnel server. Choose the feature that fits the task and review the platform-specific DNS section.

</details>

<details>
<summary>Can I use several servers at once?</summary>

Multi-proxy assigns different local ports to selected servers. A Proxy Chain creates a route through an entry and an exit. Read both sections before choosing a setup and consider the additional resource use.

</details>

<details>
<summary>Will an exit country guarantee access to a particular service?</summary>

The selected provider’s available exits and the destination’s policies decide availability. Services can also consider account region, IP reputation, DNS and other signals. A country preference provides no universal access guarantee.

</details>

<details>
<summary>Why is this GitHub repository small compared with the installer?</summary>

The repository contains public documentation and assets. Download the platform installer from Releases. The application includes runtime components, while the component-source ZIP serves the separate source and license information described in THIRD-PARTY.md.

</details>

<a name="updates"></a>

## 23. Updating and preserving your setup

Get releases from the [Android release page](https://github.com/TANKDEMPS3Y/REVO-for-android/releases). Back up important profiles privately, read the release notes, verify the matching file checksum and install the new signed APK over the existing installation.

Android checks the application ID, version and signing identity. If a package conflict appears, compare the installed application with this release before removing anything. Uninstalling clears local data. Keep a copy of configurations and account information you need before taking that step.

After updating, check your selected server, mode, per-app VPN selection, routing and DNS. Keep the earlier APK until the new version works on your device. The release’s component-source ZIP is available for the purpose described in [THIRD-PARTY.md](THIRD-PARTY.md) and is separate from the normal APK installation.

<a name="reference"></a>

## 24. Version and component reference

This guide describes the features and limits of **2.4.0**. Read the matching release notes when you move to a later release.

| Item | Version or status |
| --- | --- |
| REVO | 2.4.0 |
| Platform | Android 7+, ARM64 and x86_64 |
| Xray | 26.12.22 |
| Aether | 2.5.4 |
| Soar | 0.2.6 |
| REVO application source | Closed source |
| Independent component notices | [THIRD-PARTY.md](THIRD-PARTY.md) |
| Changes in this release | [RELEASE-NOTES-2.4.0.md](RELEASE-NOTES-2.4.0.md) |

Android 10+ is recommended for Aether. The current core has not been verified on Android 7–9, and 32-bit native binaries are not provided.

A core version is one part of compatibility. The configuration, transport, DNS settings, network route and provider availability also affect the result. The independent component-source archive does not make the proprietary REVO interface or application source public.

<a name="glossary"></a>

## 25. Glossary

| Term | Meaning in this guide |
| --- | --- |
| Profile / config | Saved connection information for a server or a chain. |
| Subscription | A URL that supplies a managed collection of profiles. |
| Core | The underlying program handling a connection protocol. |
| Local proxy | An HTTP or SOCKS listener that an application can connect to on the device. |
| Upstream proxy | A remote proxy used as part of the outgoing route. |
| Entry / exit | The first and final servers in a two-hop chain. |
| Resolver | A service that answers DNS queries. |
| Routing rule | A condition and an action deciding how matching traffic is handled. |
| CIDR | A notation for an IP network range, such as `192.168.0.0/16`. |
| MTU | Maximum packet size on an interface. Affects compatibility and overhead. |
| SNI | A server name used during a TLS handshake. |
| Fingerprint | A selectable TLS client behaviour where supported. |
| Real delay | Timing of a request through a tested connection path. |
| SHA-256 | A file checksum used to compare a download with a published value. |

The examples in this guide use reserved domains and private/local addresses where possible. They are explanatory values and need to be replaced with your own intended configuration.

<a name="support"></a>

## 26. Get help and report an issue

Use this platform’s [Issues page](https://github.com/TANKDEMPS3Y/REVO-for-android/issues) to report a problem. Search existing reports first so related evidence stays together. Ask the configuration provider about account access, quota and profile validity when those are involved.

A useful report includes the following information.

1. REVO version, operating system version and device architecture.
2. Connection mode and profile family, with credentials removed.
3. Short reproduction steps from opening the app to observing the failure.
4. The expected result and the result you actually observed.
5. Whether it happens on Wi-Fi, mobile data or both, and whether a simpler known working profile succeeds.
6. A screenshot or short relevant error excerpt after removing private information.

**Before posting publicly**, remove subscription URLs, passwords, tokens, private keys, real QR codes, account details and addresses you want to keep private. Use invented values for examples. A public issue is unsuitable for a real configuration or personal backup.

See the [release notes](RELEASE-NOTES-2.4.0.md) for version changes, [third-party notices](THIRD-PARTY.md) for independent component terms and [Releases](https://github.com/TANKDEMPS3Y/REVO-for-android/releases) for application downloads.
