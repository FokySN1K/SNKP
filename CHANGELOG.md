# Changelog

## v1.0.70 (2026-12-06)

**Bug Fixes**

- Point the update check at the SerenitasNoctis fork (501fd4a)

## v1.0.69 (2026-11-21)

**Features**

- **proxies** the test all button is back in the proxies bar; the delay chart now breaks on failed checks and overlays the road time (f23f25f)

## v1.0.68 (2026-11-21)

**Features**

- **proxies** Open the full explanation of the metrics from the menu (c65baf4)

## v1.0.67 (2026-11-21)

**Features**

- **proxies** Show the road time beside the delay and sort by it (72e2733)

## v1.0.66 (2026-11-20)

**Features**

- **core** The bundled core keeps a healthy pool from being retested and marks a node failed only when its connection ended without an answer. (8fcd0fe)

**Bug Fixes**

- **home** A page that comes or goes in the navigation no longer leaves the content area blank. (1c622b3)
- **proxies** The node details now show the dial time the core measured. (679d872)

## v1.0.65 (2026-11-20)

**Features**

- **proxies** The node details show the dial time beside the full delay, and the bundled core reports it. (49f66c9)

**Bug Fixes**

- **app** The app forgets the delays of the previous profile, waits for the core state before calling it, and keeps its pattern cache bounded. (cd01034)

## v1.0.64 (2026-11-20)

**Bug Fixes**

- **windows** Name the taskbar id so a pinned icon keeps its page (79b13bd)
- **buttons** Keep a hover from greying and rocking a tonal button (2ee738b)

## v1.0.63 (2026-11-20)

**Features**

- **proxies** on desktop, the proxy card now carries an info button that opens the exit sheet, which names the group, the rotation in the pool and the node marks. (c66489d)

**Bug Fixes**

- **dock** the dock button no longer rocks under a mouse press, and the popup opens from its resting frame. (d79c788)

**Performance**

- **core** calls, games and QUIC traffic cost less CPU, a pool with many nodes opens new connections faster, applying a profile no longer freezes traffic, and HTTPUpgrade links convert correctly. (e1d1cc4)

## v1.0.62 (2026-11-19)

**Bug Fixes**

- **core** A broken pinned node no longer keeps the route: the pool dials a live node and the card says the pin is skipped. (0eb649d)

## v1.0.61 (2026-11-18)

**Bug Fixes**

- **proxies** Proxy cards keep their red timeouts after a restart. (2f947f2)

## v1.0.60 (2026-11-18)

**Bug Fixes**

- **windows** The Windows uninstaller asks about deleting your data in the installer's language (fdbd024)

## v1.0.59 (2026-11-18)

**Bug Fixes**

- **proxies** Proxy delays stay on the cards after the app is closed and reopened (418c5cb)

## v1.0.58 (2026-11-18)

**Bug Fixes**

- **proxies** Proxy cards and collapsed groups show the delay the Core already measured (1fdf66d)

## v1.0.57 (2026-11-18)

**Features**

- **core** The node pinned in a url-test-pool group now stays on the route even when a health check marks it unavailable or suspicious, so the pin no longer silently stops acting. (b6affa2)
- **proxies** The group state shows how many members of the pool can carry traffic now, and a pin held on a node a check marked out of play is named in the header. (07e6315)

## v1.0.56 (2026-11-18)

**Features**

- **proxies** Groups now show what the route means: a silent member is marked, a pin the group routes around is named with its reason, the info sheet shows the rotation and the group history, and the node list no longer jumps while delays are equal. (ecdfa80)

## v1.0.55 (2026-11-18)

**Features**

- **core** The core now splits a connection's dial time between the cascade candidates, so an empty or rejecting candidate can no longer hang or kill the first connection, and every group can explain why it routes through the current node. (a44c832)

## v1.0.54 (2026-11-16)

**Bug Fixes**

- **core** url-test, fallback and load-balance groups no longer deadlock their own health check, so a failed node cannot hang the group's traffic. (21ca768)

## v1.0.53 (2026-11-16)

**Features**

- **core** Cold url-test-pool checks can be ordered with `ordered`. A pool a connection is waiting for moves its check to the front of the queue, and `probe-order: parallel` returns to the previous all-at-once sweep. (46040ce)
- **logs** The exported log now includes [NET] and [VPN] lines — network switches, DNS changes, the tun handshake and a revoked VPN — so a dropped connection can be traced to the event that started it. (58c81b3)
- **icon** The status-bar and Quick Settings marks carry a heavier ring and a larger orb, so the wreath keeps its shape when Android draws it small. (25213b2)

## v1.0.52 (2026-11-16)

**Features**

- **core** A group that starts with nothing measured looks for a working member ahead of a running sweep and stops holding the queue once one answers, so the startup check reaches a live line sooner when several groups share the same providers. (c75168b)

## v1.0.51 (2026-11-16)

**Features**

- **core** A node that died after the last sweep no longer takes the next connection down, one silent incident no longer escalates to the five-minute cap in a second, and the emergency test now reaches the whole node list. (832be1c)
- **icon** The app wears the supplied glowing wreath, larger on the home screen and in the recents card, and the desktop and window icons match it (8476b75)

## v1.0.50 (2026-11-15)

**Features**

- **core** A node that accepts the handshake and then stays silent is dropped after one connection, so a dead line becomes a quick reconnect instead of a stall; a stuck attempt now gives up after 1.5 s and the first probe result arrives within 300 ms. (4b169c7)

## v1.0.49 (2026-11-14)

**Features**

- **icon** The app icon, the tray and the menu bar now share one wreath (adc8b05)

## v1.0.48 (2026-11-14)

**Features**

- **dns** every DNS option has an explanation behind an info button, and the DNS section exposes fallback-hedge-delay, nameserver-max-fails and nameserver-cooldown. (f3649fb)

## v1.0.47 (2026-11-14)

**Features**

- **core** DNS now falls back after fallback-hedge-delay instead of waiting out a dead nameserver, and a nameserver that keeps failing is skipped for a while. (8593bdf)

## v1.0.46 (2026-11-13)

**Bug Fixes**

- **update** The update strip now stops when the download ends, so the ready message and its install button appear once. (1be579f)

## v1.0.45 (2026-11-13)

**Features**

- **icon** A new icon, three concentric gates around a tunnel core, on the launcher, the Quick Settings tile and the notification. (18320b5)

## v1.0.44 (2026-11-13)

**Features**

- **update** Release downloads and installs report their progress in a thin strip at the top of the home screen. (32f9cac)
- **icon** A new icon: the linked mark with the SNKP wordmark beneath it, on every platform and launcher size. (7861218)
- **brand** The app is now SNKP: window titles, tray menu, notifications and package names follow the new name, while existing settings, proxies and backups stay where they are. (6011d5e)

## v1.0.43 (2026-11-10)

**Features**

- **core** Fake IP is kept only for proxied domains when the profile asks for it. (797eada)
- **proxies** A node's sheet shows its health and delay history, and the route map shows the IP quality behind each target. (b99a86a)
- **core** The core can now tell the app how healthy a node is and which targets the rules use. (1412de0)

## v1.0.42 (2026-11-10)

**Bug Fixes**

- **dashboard** Name the exit node only while the tunnel proxies (ca93d09)

## v1.0.41 (2026-11-10)

**Features**

- **core** Measure a lazy pool before the first dial (41d9853)

## v1.0.40 (2026-11-09)

**Bug Fixes**

- **proxies** DIRECT and the other built-in adapters keep their places in a delay sort, and a network switch re-measures the pool at once (f296b07)

## v1.0.39 (2026-11-09)

**Bug Fixes**

- **proxies** Group cards keep their places with delay sorting, and a test from the tray no longer moves them (3285621)

## v1.0.38 (2026-11-09)

**Features**

- Linux packages (AppImage, deb and rpm) are published too (33b2fb6)
- **access** Access control starts as a blacklist and greys the app list out while it is off (f8c14ef)

## v1.0.37 (2026-11-09)

**Features**

- **core** Report a network change and share single-node tests (d64b003)

**Bug Fixes**

- **access** Show the real switch state and keep the list still (2bcb6fc)

## v1.0.36 (2026-11-09)

**Features**

- **access** Default on, whitelist-only marks, tunnel re-create (d8451dd)

## v1.0.35 (2026-11-09)

**Features**

- **access** Access control replaces VPN exclusions, shows the exit each profile rule picks, and follows PROCESS-NAME rules from downloaded rule-sets, including regex and wildcard patterns. (7ec3bb3)

## v1.0.34 (2026-11-09)

**Features**

- **vpn** Let the profile's process rules shape the tunnel exclusions (ada8af9)

**Bug Fixes**

- **profile** Read the auto-update interval in seconds (e0e69e6)
- **app** Keep the auto-update timer chain alive (40d2418)

## v1.0.33 (2026-11-08)

**Features**

- **core** Notify when the REALITY hello keeps its preset (e76c0e4)

## v1.0.32 (2026-11-08)

**Features**

- **profile** Take the refresh interval from the profile (391b21c)

## v1.0.31 (2026-11-08)

Internal improvements only.

## v1.0.30 (2026-11-08)

Internal improvements only.

## v1.0.29 (2026-11-08)

Internal improvements only.

## v1.0.28 (2026-11-08)

Internal improvements only.

## v1.0.27 (2026-11-08)

Internal improvements only.

## v1.0.26 (2026-11-08)

Internal improvements only.

## v1.0.25 (2026-11-07)

**Bug Fixes**

- **android** Take the release key from the secrets alone (385e889)

## v1.0.24 (2026-11-07)

**Bug Fixes**

- **android** Sign every release with one committed key (1697505)

## v1.0.23 (2026-11-07)

Internal improvements only.

## v1.0.22 (2026-11-07)

**Bug Fixes**

- **system** Treat a cancelled elevation as a refusal (8e7403d)
- **providers** Unfreeze a group whose check never ended (be0329c)
- **update** Take an archive a release page publishes without a size (e5c92c1)

## v1.0.21 (2026-11-07)

**Features**

- **app** Follow a recovering group and share the logs (b01a45f)

## v1.0.20 (2026-11-07)

**Features**

- **proxies** Queue in purple, measure in blue and pin groups in a selector (906cb45)
- **update** Keep a release download off the UI and offer the install (52e4e89)

## v1.0.19 (2026-11-06)

**Features**

- **proxies** Purple probe cards and a four-state group header (ffedc0b)

## v1.0.18 (2026-11-06)

**Features**

- **update** Download with progress, resume and a digest check (e6d7da0)

## v1.0.17 (2026-11-06)

**Features**

- **proxies** Pulse only the node the Core is probing (67ffccb)
- **core** Report the start of every probe (d12a775)

## v1.0.16 (2026-11-05)

**Features**

- **proxies** Mark the nodes a pool takes out of rotation (1a156f2)

## v1.0.15 (2026-11-05)

Internal improvements only.

## v1.0.14 (2026-11-05)

Internal improvements only.

## v1.0.13 (2026-11-05)

Internal improvements only.

## v1.0.12 (2026-11-05)

**Features**

- **dashboard** Show the exit node on the status card (7f9e5dc)

## v1.0.11 (2026-11-04)

**Features**

- **vpn** Show the endpoint a node dials and the key it uses (b7cbcd6)

## v1.0.10 (2026-11-04)

**Bug Fixes**

- **android** Serve the downloaded update from the external files root (d3d638f)
- **update** Read the release archives from the page when the API is out (5d8c60a)

## v1.0.9 (2026-11-04)

**Features**

- **disclaimer** Acknowledge the terms with one check box (87bf7ed)

## v1.0.8 (2026-11-04)

**Features**

- **android** Install the update without leaving the app (2f314b3)

**Bug Fixes**

- **android** Apply a changed app list to a fresh tunnel (08d1286)

## v1.0.7 (2026-11-04)

**Bug Fixes**

- **proxies** Hold a group's delay test to its own cards (6f161f4)

## v1.0.6 (2026-11-04)

**Features**

- **app** Update from inside the app (52e1a7a)
- **proxies** Tint the cards by delay and pulse the tested ones (a6d67d3)
- **proxies** Test a group through its own check (0f7c920)
- **core** Move to the core that re-decides a tested group (cbfaa54)

**Bug Fixes**

- **core** Keep the inbounds in the app's hands (03a1193)

## v1.0.5 (2026-11-03)

**Features**

- **core** Route pool cold starts by the first measured member (9fbf4a1)

**Bug Fixes**

- **android** Show preinstalled launcher apps in the per-app list (d8c3595)

## v1.0.4 (2026-11-03)

**Features**

- **core** Move to the reworked group dial core (f964928)
- Import from the clipboard and show a whole node name on a long press (00ef943)

## v1.0.3 (2026-10-31)

Internal improvements only.

## v1.0.2 (2026-10-30)

**Features**

- **core** Update the core to Alpha v1.0.2 (6817481)
- **core** Support the url-test-pool and cascade proxy groups of the fork core (411f4bb)

## v0.9.2 (2026-10-24)

**Features**

- **access** Access control state shown in a bar at the bottom (e8aac17)
- **config** Optional general overrides; settings apply sooner (5d6552d)
- **dashboard** IP quality cached for 3 days; simpler Android dashboard (8176cce)
- Update the core to mihomo v1.19.33 (0817c3b)
- **tray** Colored tray status icons; monochrome option on macOS (bbfafde)
- **desktop** Sidebar blur; Windows fixes; keeps system proxies FlClash didn't set (6928521)
- **profiles** Profile QR codes, phone-to-TV links, more proxy fields (eaaf3e3)
- **proxies** Add proxies to local proxies; adjustable delay test timeout (0f9f89c)
- **theme** Higher-contrast dark mode and a refreshed app icon (a4fc067)
- **ui** iOS-style docked search and menus; bar buttons lift on hover (0d98a9d)
- **ui** iOS-style switches, stretchy sheets, menus and long-press reordering (ae902ed)
- **ui** Pages scroll under the Android navigation bar (4837fb3)
- **core** Clear the DNS cache by hand or on network change (09e7e56)

**Bug Fixes**

- **android** Opening the app no longer reloads a running VPN (99b3381)

**Performance**

- **editor** Smoother editor for large files and in sheets (7035edd)

## v0.9.1 (2026-10-17)

**Breaking Changes**

- **network** Desktop TUN keys follow the profile unless picked; changed values carry over (cb08088)

**Features**

- **l10n** French, Spanish and Korean translations (f43755c)
- **android** No more Firebase analytics or crash reporting (bc72bba)
- **network** Per-key desktop TUN settings; system proxy and tray fixes (cb08088)
- **theme** Redesigned theme colors and color styles (5eafd7a)
- **dashboard** A redesigned dashboard around the current exit (9bd258f)
- **profiles** Profile-detail resources and include-all in custom groups (0bac500)
- **proxies** Proxy groups as cards, group tabs as chips (2ea52fd)
- **views** Sortable tables for connections, requests and DNS (da6fb0a)
- **ui** Optional two-tier Liquid Glass and slide-to-pick menus (7c9627f)
- **ui** iOS-style surfaces, alerts and sheets; clearer TV focus (9bd2286)

**Bug Fixes**

- **ui** Fix pasting and Chinese input in text fields (5607f70)
- **core** Large profiles no longer crash; downloads trust core CAs (5984c16)

**Performance**

- **android** Smoother Android UI while the proxy is busy (2201c19)

## v0.9.0 (2026-10-14)

**Breaking Changes**

- **views** DNS and NTP override toggles are removed; picked keys apply to every profile (491fae1)
- **database** Custom overwrites are removed; rebuild them as custom profiles (1677024)

**Features**

- **views** Per-key DNS, NTP, sniffer and TUN settings (491fae1)
- **profiles** Custom profiles (3abda78)
- **ui** Stacked sheets, context menus and a sort mode (8c43053)
- **providers** DNS, Hosts and ports apply without a restart (532ebf0)
- **android** Launcher shortcuts and one-step on-demand access (d3fa225)
- **core** Share link import and mrs rule sets (2fa2f7f)

**Bug Fixes**

- **database** Unreadable settings no longer block startup or restores (1677024)
- **desktop** Windows and Linux desktop fixes (94a25f4)
- **core,helper** The elevated Core only answers its owner (d780cb8)

## v0.8.99 (2026-10-03)

**Features**

- **editor** Editor word wrap and snippets (e131675)
- **dashboard** More dashboard cards (e62afb7)
- **views** Hide timed-out nodes and search every list (8378c70)
- **ui** Sidebar, floating dock and drag to go back (841d603)
- **ui** New app glyphs, empty states and theme page (ee6a497)
- **overwrite** Invalid override warnings and rule presets (46fb7fe)
- **config** DNS query log and per-key DNS/NTP overrides (a390a42)
- **core** Proxied service checks and outbound IP risk (8068e68)
- **platform** Tray hotkeys, node delays and a delay test (1e97716)

**Bug Fixes**

- **core** A changed resource link is now used by the next sync and by auto update (ff23f30)
- **core** DNS lookups no longer fail on networks that report no DNS servers (e55f6d1)
- **proxies** Smaller icons in icon-only group headers (786a6ab)
- **core,android** Push notifications reconnect in Doze (1e9955d)
- **backup,database** Restores never apply halfway (bee8f24)

## v0.8.98 (2026-09-14)

**Bug Fixes**

- **resources** Refresh the geo file size and time after an update finishes (c5bf5bd)
- **core** Keep the core running while Windows sleeps with the app suspended (60f371a)

## v0.8.97 (2026-09-10)

**Features**

- **ui** Rework the app UI and refresh the localization (26cfbaf)
- **app** Rework the app layer and window handling, and add proxy authentication (aaf934c)
- **desktop** Rework the desktop runners, packaging, and native build (c0fcbc0)
- **android** Rework the Android VPN service and lifecycle handling (ae29f38)
- **plugins** Rework the desktop plugins and add the Helper service and Rust bridge (adf715f)
- **core** Rework the core IPC and process lifecycle (c6eaa0a)

<!-- changelog:frozen -->
<!-- Entries below predate the structured pipeline. Their wording is kept as written; only the heading and list style were normalized. -->

## v0.8.96 (2026-08-17)

- Optimize commented policy
- Fix whole group delay test failing on Windows
- Optimize package icon loading and connections polling

## v0.8.95 (2026-08-14)

- Optimize core service
- Optimize Android TV launcher icon
- Optimize back navigation
- Optimize more details
- Fix some issues
- Optimize app layout
- Optimize focus control
- Adjust android process

## v0.8.94 (2026-07-11)

- Fix macos performance issue
- Support custom global-ua
- Update core
- Optimize some details
- Fix linux silent launching not working

## v0.8.93 (2026-05-29)

- Support custom overwrite
- Support run on demand
- Optimize windows ipc
- Optimize windows arm64
- Optimize build
- Optimize some details
- Update core

## v0.8.92 (2026-02-02)

- Add sqlite store
- Optimize android quick action
- Optimize backup and restore
- Optimize more details

## v0.8.91 (2025-12-12)

- Fix windows some issues
- Optimize overwrite handle
- Optimize access control page
- Optimize some details

## v0.8.90 (2025-10-08)

- Fix android tile service
- Support append system DNS
- Fix some issues
- Update changelog

## v0.8.89 (2025-09-27)

- Fix some issues
- Optimize Windows service mode
- Update core
- Update changelog

## v0.8.88 (2025-09-23)

- Add android separates the core process
- Support core status check and force restart
- Optimize proxies page and access page
- Update flutter and pub dependencies
- Update go version
- Optimize more details
- Update changelog

## v0.8.87 (2025-07-29)

- Optimize desktop view
- Optimize logs, requests, connection pages
- Optimize windows tray auto hide
- Optimize some details
- Update core
- Update changelog

## v0.8.86 (2025-06-15)

- Fix windows tun issues
- Optimize android get system dns
- Optimize more details
- Update changelog

## v0.8.85 (2025-06-07)

- Support override script
- Support proxies search
- Support svg display
- Optimize config persistence
- Add some scenes auto close connections
- Update core
- Optimize more details

## v0.8.84 (2025-05-01)

- Fix windows service verify issues
- Update changelog

## v0.8.83 (2025-05-01)

- Add windows server mode start process verify
- Add linux deb dependencies
- Add backup recovery strategy select
- Support custom text scaling
- Optimize the display of different text scale
- Optimize windows setup experience
- Optimize startTun performance
- Optimize android tv experience
- Optimize default option
- Optimize computed text size
- Optimize hyperOS freeform window
- Add developer mode
- Update core
- Optimize more details
- Add issues template
- Update changelog

## v0.8.82 (2025-04-18)

- Optimize android vpn performance
- Add custom primary color and color scheme
- Add linux nad windows arm release
- Optimize requests and logs page
- Fix map input page delete issues
- Update changelog

## v0.8.81 (2025-04-08)

- Add rule override
- Update core
- Optimize more details
- Update changelog

## v0.8.80 (2025-03-10)

- Optimize dashboard performance
- Fix some issues
- Fix unselected proxy group delay issues
- Fix asn url issues
- Update changelog

## v0.8.79 (2025-03-07)

- Fix tab delay view issues
- Fix tray action issues
- Fix get profile redirect client ua issues
- Fix proxy card delay view issues
- Add Russian, Japanese adaptation
- Fix some issues
- Update changelog

## v0.8.78 (2025-03-05)

- Fix list form input view issues
- Fix traffic view issues
- Update changelog

## v0.8.77 (2025-03-05)

- Optimize performance
- Update core
- Optimize core stability
- Fix linux tun authority check error
- Fix some issues
- Fix scroll physics error
- Update changelog

## v0.8.75 (2025-02-09)

- Add windows storage corruption detection
- Fix core crash caused by windows resource manager restart
- Optimize logs, requests, access to pages
- Fix macos bypass domain issues
- Update changelog

## v0.8.74 (2025-02-03)

- Fix some issues
- Update changelog

## v0.8.73 (2025-02-02)

- Update popup menu
- Add file editor
- Fix android service issues
- Optimize desktop background performance
- Optimize android main process performance
- Optimize delay test
- Optimize vpn protect
- Update changelog

## v0.8.72 (2025-01-10)

- Update core
- Fix some issues
- Update changelog

## v0.8.71 (2025-01-09)

- Remake dashboard
- Optimize theme
- Optimize more details
- Update flutter version
- Update changelog

## v0.8.70 (2024-12-09)

- Support better window position memory
- Add windows arm64 and linux arm64 build script
- Optimize some details

## v0.8.69 (2024-12-06)

- Remake desktop
- Optimize change proxy
- Optimize network check
- Fix fallback issues
- Optimize lots of details
- Update change.yaml
- Fix android tile issues
- Fix windows tray issues
- Support setting bypassDomain
- Update flutter version
- Fix android service issues
- Fix macos dock exit button issues
- Add route address setting
- Optimize provider view
- Update changelog
- Update CHANGELOG.md

## v0.8.67 (2024-11-09)

- Add android shortcuts
- Fix init params issues
- Fix dynamic color issues
- Optimize navigator animate
- Optimize window init
- Optimize fab
- Optimize save

## v0.8.66 (2024-10-26)

- Fix the collapse issues
- Add fontFamily options

## v0.8.65 (2024-10-26)

- Update core version
- Update flutter version
- Optimize ip check
- Optimize url-test

## v0.8.64 (2024-10-12)

- Update release message
- Init auto gen changelog
- Fix windows tray issues
- Fix urltest issues
- Add auto changelog
- Fix windows admin auto launch issues
- Add android vpn options
- Support proxies icon configuration
- Optimize android immersion display
- Fix some issues
- Optimize ip detection
- Support android vpn ipv6 inbound switch
- Support log export
- Optimize more details
- Fix android system dns issues
- Optimize dns default option
- Fix some issues
- Update readme

## v0.8.60 (2024-09-17)

- Fix build error2
- Fix build error
- Support desktop hotkey
- Support android ipv6 inbound
- Support android system dns
- fix some bugs

## v0.8.59 (2024-09-09)

- Fix delete profile error

## v0.8.58 (2024-09-08)

- Fix submit error 2
- Fix submit error
- Optimize DNS strategy
- Fix the problem that the tray is not displayed in some cases
- Optimize tray
- Update core
- Fix some error

## v0.8.57 (2024-09-02)

- Fix tun update issues
- Add DNS override
- Fixed some bugs
- Optimize more detail
- Add Hosts override

## v0.8.56 (2024-08-26)

- fix android tip error
- fix windows auto launch error

## v0.8.55 (2024-08-25)

- Fix windows tray issues
- Optimize windows logic
- Optimize app logic
- Support windows administrator auto launch
- Support android close vpn

## v0.8.53 (2024-08-15)

- Change flutter version
- Support profiles sort
- Support windows country flags display
- Optimize proxies page and profiles page columns

## v0.8.52 (2024-08-11)

- Update flutter version
- Update version
- Update timeout time
- Update access control page
- Fix bug

## v0.8.51 (2024-08-05)

- Optimize provider page
- Optimize delay test
- Support local backup and recovery
- Fix android tile service issues

## v0.8.49 (2024-07-31)

- Fix linux core build error
- Add proxy-only traffic statistics
- Update core
- Optimize more details
- Merge pull request #140 from txyyh/main
- 添加自建 F-Droid 仓库相关 workflow
- Rename readme fingerprint
- Rename workflow deploy repo name
- Add download guide to README
- Add push release files to fdroid-repo

## v0.8.48 (2024-07-25)

- Optimize proxies page
- Fix ua issues
- Optimize more details

## v0.8.47 (2024-07-22)

- Fix windows build error

## v0.8.46 (2024-07-22)

- Update app icon
- Fix desktop backup error
- Optimize request ua
- Change android icon
- Optimize dashboard

## v0.8.44 (2024-07-18)

- Remove request validate certificate
- Sync core

## v0.8.43 (2024-07-18)

- Fix windows error

## v0.8.42 (2024-07-18)

- Fix setup.dart error
- Fix android system proxy not effective
- Add macos arm64

## v0.8.41 (2024-07-17)

- Optimize proxies page
- Support mouse drag scroll
- Adjust desktop ui
- Revert "Fix android vpn issues"
- This reverts commit 891977408e6938e2acd74e9b9adb959c48c79988.

## v0.8.40 (2024-07-15)

- Fix android vpn issues
- Fix android vpn issues
- Rollback partial modification

## v0.8.39 (2024-07-15)

- Fix the problem that ui can't be synchronized when android vpn is occupied by an external
- Override default socksPort,port

## v0.8.38 (2024-07-14)

- Fix fab issues

## v0.8.37 (2024-07-14)

- Update version
- Fix the problem that vpn cannot be started in some cases
- Fix the problem that geodata url does not take effect

## v0.8.36 (2024-07-13)

- Update ua
- Fix change outbound mode without check ip issues
- Separate android ui and vpn
- Fix url validate issues 2
- Add android hidden from the recent task
- Add geoip file
- Support modify geoData URL

## v0.8.35 (2024-07-07)

- Fix url validate issues
- Fix check ip performance problem
- Optimize resources page

## v0.8.34 (2024-07-04)

- Add ua selector
- Support modify test url
- Optimize android proxy
- Fix the error that async proxy provider could not selected the proxy

## v0.8.33 (2024-07-01)

- Fix android proxy error
- Fix submit error
- Add windows tun
- Optimize android proxy
- Optimize change profile
- Update application ua
- Optimize delay test

## v0.8.32 (2024-06-28)

- Fix android repeated request notification issues

## v0.8.31 (2024-06-28)

- Fix memory overflow issues

## v0.8.30 (2024-06-27)

- Optimize proxies expansion panel 2
- Fix android scan qrcode error

## v0.8.29 (2024-06-27)

- Optimize proxies expansion panel
- Fix text error

## v0.8.28 (2024-06-26)

- Optimize proxy
- Optimize delayed sorting performance
- Add expansion panel proxies page
- Support to adjust the proxy card size
- Support to adjust proxies columns number
- Fix autoRun show issues
- Fix Android 10 issues
- Optimize ip show

## v0.8.26 (2024-06-22)

- Add intranet IP display
- Add connections page
- Add search in connections, requests
- Add keyword search in connections, requests, logs
- Add basic viewing editing capabilities
- Optimize update profile

## v0.8.25 (2024-06-19)

- Update version
- Fix the problem of excessive memory usage in traffic usage.
- Add lightBlue theme color
- Fix start unable to update profile issues
- Fix flashback caused by process

## v0.8.23 (2024-06-16)

- Add build version
- Optimize quick start
- Update system default option

## v0.8.22 (2024-06-16)

- Update build.yml
- Fix android vpn close issues
- Add requests page
- Fix checkUpdate dark mode style error
- Fix quickStart error open app
- Add memory proxies tab index
- Support hidden group
- Optimize logs
- Fix externalController hot load error

## v0.8.21 (2024-06-13)

- Add tcp concurrent switch
- Add system proxy switch
- Add geodata loader switch
- Add external controller switch
- Add auto gc on trim memory
- Fix android notification error

## v0.8.20 (2024-06-12)

- Fix ipv6 error
- Fix android udp direct error
- Add ipv6 switch
- Add access all selected button
- Remove android low version splash

## v0.8.19 (2024-06-10)

- Update version
- Add allowBypass
- Fix Android only pick .text file issues

## v0.8.18 (2024-06-09)

- Fix search issues

## v0.8.17 (2024-06-09)

- Fix LoadBalance, Relay load error
- Fix build.yml4
- Fix build.yml3
- Fix build.yml2
- Fix build.yml
- Add search function at access control
- Fix the issues with the profile add button to cover the edit button
- Adapt LoadBalance and Relay
- Add arm
- Fix android notification icon error

## v0.8.16 (2024-06-08)

- Add one-click update all profiles
- Add expire show

## v0.8.15 (2024-06-06)

- Temp remove tun mode
- Remove macos in workflow
- Change go version

## v0.8.14 (2024-06-06)

- Update Version
- Fix tun unable to open

## v0.8.13 (2024-06-06)

- Optimize delay test2
- Optimize delay test
- Add check ip
- add check ip request

## v0.8.12 (2024-06-06)

- Fix the problem that the download of remote resources failed after GeodataMode was turned on, which caused the
  application to flash back.
- Fix edit profile error
- Fix quickStart change proxy error
- Fix core version

## v0.8.10 (2024-06-05)

- Fix core version

## v0.8.9 (2024-06-05)

- Update file_picker
- Add resources page
- Optimize more detail
- Add access selected sorted
- Fix notification duplicate creation issue
- Fix AccessControl click issue

## v0.8.7 (2024-05-31)

- Fix Workflow
- Fix Linux unable to open
- Update README.md 3
- Create LICENSE
- Update README.md 2
- Update README.md
- Optimize workFlow

## v0.8.6 (2024-05-31)

- optimize checkUpdate

## v0.8.5 (2024-05-30)

- Fix submit error

## v0.8.4 (2024-05-30)

- add WebDAV
- add Auto check updates
- Optimize more details
- optimize delayTest

## v0.8.2 (2024-05-15)

- upgrade flutter version

## v0.8.1 (2024-05-15)

- Update kernel
- Add import profile via QR code image

## v0.8.0 (2024-05-11)

- Add compatibility mode and adapt clash scheme.

## v0.7.14 (2024-05-07)

- update Version
- Reconstruction application proxy logic

## v0.7.13 (2024-05-06)

- Fix Tab destroy error

## v0.7.12 (2024-05-06)

- Optimize repeat healthcheck

## v0.7.11 (2024-05-06)

- Optimize Direct mode ui

## v0.7.10 (2024-05-06)

- Optimize Healthcheck
- Remove proxies position animation, improve performance
- Add Telegram Link
- Update healthcheck policy
- New Check URLTest
- Fix the problem of invalid auto-selection

## v0.7.8 (2024-05-05)

- New Async UpdateConfig
- add changeProfileDebounce
- Update Workflow
- Fix ChangeProfile block
- Fix Release Message Error

## v0.7.7 (2024-05-04)

- Update Selector 2

## v0.7.6 (2024-05-04)

- Update Version
- Fix Proxies Select Error

## v0.7.5 (2024-05-03)

- Fix the problem that the proxy group is empty in global mode.
- Fix the problem that the proxy group is empty in global mode.

## v0.7.4 (2024-05-03)

- Add ProxyProvider2

## v0.7.3 (2024-05-03)

- Add ProxyProvider
- Update Version
- Update ProxyGroup Sort
- Fix Android quickStart VpnService some problems

## v0.7.1 (2024-05-01)

- Update version
- Set Android notification low importance
- Fix the issue that VpnService can't be closed correctly in special cases
- Fix the problem that TileService is not destroyed correctly in some cases
- Adjust tab animation defaults
- Add Telegram in README_zh_CN.md
- Add Telegram

## v0.7.0 (2024-04-30)

- update mobile_scanner
- Initial commit
