# Stale/Closeable Package Request Analysis

**Analysis Date:** March 2026  
**Total Open Requests:** 133  
**Recommended for Closure:** 28

---

## Summary by Closure Reason

| Reason | Count | Issues |
|--------|-------|--------|
| Service Discontinued | 1 | #757 (Google Play Music) |
| Upstream Abandoned/Stale | 3 | #2879, #4961, #3299 |
| Synology Native Alternative | 4 | #2527, #3662, #2556, #4499 |
| SynoCommunity Alternative Exists | 5 | #4588, #2773, #5055, #5056, #4961 |
| Not Suitable for SPK (GUI/Kernel/Hardware) | 7 | #3942, #4476, #4499, #6959, #3930, #4482, #6783 |
| Too Complex for SPK (Docker Recommended) | 8 | #3641, #2738, #5034, #4883, #4769, #6991, #6305, #3162 |

---

## Category 1: Service Discontinued

### #757 - Google Play Music Manager
| Field | Value |
|-------|-------|
| Created | Dec 2013 |
| Last Updated | Unknown |
| 👍 Reactions | 0 |
| Comments | 0 |

**Reason:** Google Play Music was discontinued in December 2020. The service no longer exists.

**Suggested Closure Comment:**
> Closing this request as Google Play Music was discontinued by Google in December 2020. The service no longer exists, making this package request obsolete.
>
> For music streaming alternatives, consider YouTube Music (Google's replacement) or self-hosted options like Navidrome, which is available in SynoCommunity.

---

## Category 2: Upstream Abandoned/Stale (>2 years without updates)

### #2879 - Watcher 3
| Field | Value |
|-------|-------|
| Created | Aug 2017 |
| Last Updated | Sep 2017 |
| 👍 Reactions | 0 |
| Comments | 1 |
| Upstream Last Push | Feb 2020 (5+ years ago) |

**Reason:** Watcher3 has not been updated since February 2020. The project appears abandoned.

**Suggested Closure Comment:**
> Closing this request as the Watcher3 project has not been updated since February 2020 and appears to be abandoned.
>
> For movie management, consider Radarr which is actively maintained and available in SynoCommunity.

---

### #3930 - ngPost

**Moved to Category 5: Not Suitable for SPK (Qt/GUI Required)**

| Field | Value |
|-------|-------|
| Created | Mar 2020 |
| Last Updated | Apr 2020 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | 227 |
| Upstream Last Push | Jul 2024 |

**Reason:** ngPost is a C++/Qt5 application. Cross-compiling Qt for Synology is extremely complex, and the application is designed with GUI components. No community activity on this request since 2020.

**Suggested Closure Comment:**
> Closing this request due to technical complexity:
> - ngPost is built with C++/Qt and requires the Qt toolkit
> - Cross-compiling Qt for Synology architectures is extremely complex
> - While ngPost has a CLI mode, it still requires Qt libraries
> - No community interest since 2020
>
> For usenet posting, consider using Docker with the ngPost image, or alternative tools that don't require Qt.

---

### #4961 - Airsonic-Advanced
| Field | Value |
|-------|-------|
| Created | Nov 2021 |
| Last Updated | Nov 2021 |
| 👍 Reactions | 0 |
| Comments | 1 |
| Upstream Last Push | Apr 2024 (>1.5 years ago) |

**Reason:** Airsonic-Advanced has had minimal updates. Navidrome is a more actively maintained alternative already available in SynoCommunity.

**Suggested Closure Comment:**
> Closing this request as Airsonic-Advanced has had limited development activity recently.
>
> For a modern, actively maintained music streaming solution, please use **Navidrome** which is available in SynoCommunity and offers similar functionality with better performance.

---

## Category 3: Synology Native Alternative Exists

### #2527 - ez-ipupdate
| Field | Value |
|-------|-------|
| Created | Nov 2016 |
| Last Updated | Nov 2016 |
| 👍 Reactions | 1 |
| Comments | 0 |

**Reason:** ez-ipupdate last had a release in 2003. Synology DSM has built-in DDNS support for all major providers. The SynoCommunity package `ddns-go` also provides extended DDNS support.

**Suggested Closure Comment:**
> Closing this request as Synology DSM includes built-in Dynamic DNS (DDNS) support through **Control Panel > External Access > DDNS**.
>
> Additionally, SynoCommunity offers the `ddns-go` package which supports even more DDNS providers.
>
> Note: ez-ipupdate has not been updated since 2003.

---

### #3662 - Google Drive Ocaml Fuse
| Field | Value |
|-------|-------|
| Created | Mar 2019 |
| Last Updated | Dec 2020 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | 5,869 |

**Reason:** Synology DSM has native Google Drive integration through Cloud Sync.

**Suggested Closure Comment:**
> Closing this request as Synology DSM provides native Google Drive integration through **Cloud Sync**.
>
> Cloud Sync supports bidirectional sync with Google Drive and many other cloud providers, making this package unnecessary for most use cases.

---

### #5257 - open-vm-tools for DSM 7.x
| Field | Value |
|-------|-------|
| Created | May 2022 |
| Last Updated | Jun 2022 |
| 👍 Reactions | 0 |
| Comments | 4 |
| Previous PR | [#5279](https://github.com/SynoCommunity/spksrc/pull/5279) (closed Jan 2026) |

**Reason:** PR #5279 was created to address this request but was closed in January 2026 due to lack of community interest/testing. The package builds successfully but shutdown functionality had issues on DSM 7 that were never fully resolved due to lack of testers.

**Suggested Closure Comment:**
> Closing this request as PR #5279 attempted to implement this package but was closed in January 2026 due to lack of community interest and testers.
>
> The package compiled successfully, but testing revealed issues with guest shutdown functionality on DSM 7 that required further debugging. Without active testers running DSM in VMware/ESXi environments, the PR couldn't be completed.
>
> For those running DSM in VMware/ESXi who need VM tools functionality, community projects exist:
> - https://github.com/RodmanWang/synology-dsm-open-vm-tools
> - https://github.com/Grandma-Betty/synology-dsm-open-vm-tools
>
> If there is renewed interest with users willing to test, a new PR could be submitted based on the work in #5279.

---

### #2556 - Tinc VPN
| Field | Value |
|-------|-------|
| Created | Dec 2016 |
| Last Updated | Mar 2020 |
| 👍 Reactions | 0 |
| Comments | 9 |

**Reason:** Synology has built-in VPN Server package. Modern alternatives like WireGuard (via third-party) and Tailscale are also available.

**Suggested Closure Comment:**
> Closing this request due to age (8+ years) and availability of alternatives:
> - Synology's built-in **VPN Server** package supports OpenVPN, L2TP/IPSec
> - **Tailscale** is available as a native Synology package
> - SynoCommunity offers WireGuard-related tools
>
> If there's renewed interest in Tinc specifically, please open a new request with your use case.

---

### #4499 - Aquantia AQC NIC Driver
| Field | Value |
|-------|-------|
| Created | Mar 2021 |
| Last Updated | Mar 2021 |
| 👍 Reactions | 0 |
| Comments | 4 |

**Reason:** Kernel drivers cannot be packaged as SPK. They must be built against specific Synology kernel versions.

**Suggested Closure Comment:**
> Closing this request as kernel drivers cannot be distributed as SPK packages.
>
> Kernel modules must be compiled against the specific kernel version and configuration used by your DSM version and model. This requires:
> 1. Synology GPL kernel sources for your exact model
> 2. Matching toolchain
> 3. Reinstallation after every DSM update
>
> For community kernel module builds, see projects like https://github.com/bb-qq/r8152 which provide model-specific builds.

---

## Category 4: SynoCommunity Alternative Already Exists

### #2577 - Subsonic 6.0
| Field | Value |
|-------|-------|
| Created | Jan 2017 |
| Last Updated | Apr 2019 |
| 👍 Reactions | 1 |
| Comments | 1 |

**Reason:** Subsonic became proprietary/closed-source starting with version 6. Navidrome is a fully open-source alternative already available in SynoCommunity.

**Suggested Closure Comment:**
> Closing this request as Subsonic became proprietary/closed-source starting with version 6.
>
> SynoCommunity offers **Navidrome** as a fully open-source, actively maintained alternative that is compatible with Subsonic clients. It's lighter weight and offers modern features.

---

### #4588 - nymea
| Field | Value |
|-------|-------|
| Created | Apr 2021 |
| Last Updated | Jul 2022 |
| 👍 Reactions | 2 |
| Comments | 3 |
| Upstream Stars | 152 |

**Reason:** Home Assistant is already available in SynoCommunity and is a much more popular and actively maintained home automation platform.

**Suggested Closure Comment:**
> Closing this request as **Home Assistant** is available in SynoCommunity and provides comprehensive home automation functionality.
>
> Home Assistant has a much larger community (70k+ GitHub stars vs ~150 for nymea), extensive device support, and active development. It can integrate with virtually any smart home device.

---

### #2773 - JDownloader
| Field | Value |
|-------|-------|
| Created | May 2017 |
| Last Updated | Nov 2022 |
| 👍 Reactions | 1 |
| Comments | 4 |

**Reason:** JDownloader is closed-source and requires Java GUI components. pyLoad is available as an open-source alternative.

**Suggested Closure Comment:**
> Closing this request as JDownloader is closed-source and designed as a GUI application, making it unsuitable for SPK packaging.
>
> SynoCommunity offers **pyLoad** as an open-source download manager alternative with web interface support.

---

### #5055 - jesec rTorrent
### #5056 - jesec Flood
| Field | Value |
|-------|-------|
| Created | Jan 2022 |
| Last Updated | Jan 2022 |
| 👍 Reactions | 0 |
| Comments | 0 |

**Reason:** Multiple torrent clients are already available: Transmission, qBittorrent, and ruTorrent.

**Suggested Closure Comment:**
> Closing this request as SynoCommunity already offers several torrent clients:
> - **Transmission** - lightweight with web UI
> - **qBittorrent** - feature-rich with web UI
> - **ruTorrent** - rTorrent with web interface
>
> The existing options cover most use cases. If jesec's fork offers specific features you need, please detail them in a new request.

---

## Category 5: Not Suitable for SPK (GUI/Kernel/Hardware Required)

### #3942 - Qt Toolkit
| Field | Value |
|-------|-------|
| Created | Apr 2020 |
| Last Updated | Dec 2020 |
| 👍 Reactions | 0 |
| Comments | 3 |

**Reason:** Qt is a GUI framework. Synology NAS devices don't have displays. Cross-compiling Qt is extremely complex.

**Suggested Closure Comment:**
> Closing this request as Qt is a graphical user interface framework, and Synology NAS devices don't have displays attached.
>
> Qt applications are designed for systems with graphical output (monitors). For headless NAS applications, web-based interfaces are the standard approach used by SynoCommunity packages.

---

### #3807 - PiAware/FlightAware
| Field | Value |
|-------|-------|
| Created | Nov 2019 |
| Last Updated | Nov 2019 |
| 👍 Reactions | 0 |
| Comments | 0 |

**Reason:** PiAware requires specific hardware (SDR radio receiver) that is designed for Raspberry Pi GPIO. Not suitable for NAS.

**Suggested Closure Comment:**
> Closing this request as PiAware requires specialized hardware:
> - Software Defined Radio (SDR) receiver
> - Direct GPIO connections (designed for Raspberry Pi)
>
> This software is purpose-built for Raspberry Pi with attached radio hardware for aircraft tracking. A NAS doesn't have the required radio/GPIO interfaces.

---

### #4476 - Hydrus Server
| Field | Value |
|-------|-------|
| Created | Mar 2021 |
| Last Updated | Mar 2021 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | 2,948 |

**Reason:** Hydrus is a GUI-based media management application requiring wxPython (GUI toolkit). Not suitable for headless NAS.

**Suggested Closure Comment:**
> Closing this request as Hydrus is a desktop GUI application built with wxPython.
>
> Hydrus requires a graphical display and is designed for interactive desktop use, not headless server operation. Docker with VNC/noVNC would be needed for remote access.
>
> For server-based media management, consider alternatives like **Kavita** (available in SynoCommunity).

---

### #6959 - dialog/whiptail
| Field | Value |
|-------|-------|
| Created | Feb 2026 |
| Last Updated | Feb 2026 |
| 👍 Reactions | 0 |
| Comments | 0 |

**Reason:** This is a request to add tools to SynoCli-misc, not a new package. The ncurses library is already available.

**Suggested Closure Comment:**
> This appears to be a feature request to add `dialog` to the SynoCli-misc package rather than a new package request.
>
> Please open this as a feature enhancement issue for the existing **SynoCli-misc** package, or consider that:
> - `ncurses` is available as a cross-compile dependency
> - Shell scripts can use built-in `read` and `select` for basic interactivity

---

## Category 6: Too Complex for SPK (Docker Recommended)

### #3641 - PeerTube
| Field | Value |
|-------|-------|
| Created | Feb 2019 |
| Last Updated | Sep 2021 |
| 👍 Reactions | 6 |
| Comments | 1 |
| Upstream Stars | 14,521 |

**Reason:** PeerTube requires Node.js, PostgreSQL, Redis, and FFmpeg with complex configuration. Docker is the recommended deployment method.

**Suggested Closure Comment:**
> Closing this request as PeerTube has complex infrastructure requirements:
> - Node.js runtime
> - PostgreSQL database
> - Redis cache
> - FFmpeg with specific codec support
> - WebTorrent/ActivityPub federation
>
> The official recommendation is Docker deployment. Synology's Container Manager (Docker) is the appropriate solution for running PeerTube on a NAS.
>
> Reference: https://docs.joinpeertube.org/install/docker

---

### #2738 - Cozy
| Field | Value |
|-------|-------|
| Created | Apr 2017 |
| Last Updated | Feb 2018 |
| 👍 Reactions | 0 |
| Comments | 1 |

**Reason:** Cozy has pivoted to a SaaS model. Self-hosting is limited and complex.

**Suggested Closure Comment:**
> Closing this request as Cozy has pivoted primarily to a SaaS (Software as a Service) model.
>
> While self-hosting is technically possible, the focus is on their hosted service, and the self-hosted version has limited documentation and support.
>
> For similar functionality, consider **Nextcloud** which is available in SynoCommunity and provides file sync, calendar, contacts, and more.

---

### #3162 - FileRun
| Field | Value |
|-------|-------|
| Created | Feb 2018 |
| Last Updated | Feb 2018 |
| 👍 Reactions | 0 |
| Comments | 5 |

**Reason:** FileRun is commercial software (not open source) requiring PHP and database. The request even mentions "paid job".

**Suggested Closure Comment:**
> Closing this request as FileRun is commercial/proprietary software, not open source.
>
> SynoCommunity focuses on open-source packages. For file management alternatives:
> - **File Browser** - available in SynoCommunity
> - **Nextcloud** - available in SynoCommunity
> - Synology's native **File Station**

---

### #5034 - FOG Project
| Field | Value |
|-------|-------|
| Created | Dec 2021 |
| Last Updated | Dec 2021 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | 1,499 |

**Reason:** FOG requires TFTP server, PXE boot infrastructure, Apache, MySQL/MariaDB. Too complex for SPK.

**Suggested Closure Comment:**
> Closing this request as FOG Project requires significant infrastructure:
> - TFTP server for PXE boot
> - DHCP configuration (conflicts with router)
> - Apache web server
> - MySQL/MariaDB database
> - NFS exports
>
> This level of complexity is better suited for Docker or a dedicated server. FOG provides official Docker images.

---

### #4883 - Heimdall Dashboard
| Field | Value |
|-------|-------|
| Created | Sep 2021 |
| Last Updated | Sep 2021 |
| 👍 Reactions | 0 |
| Comments | 1 |
| Upstream Stars | 9,010 |

**Reason:** Heimdall requires PHP/Laravel with web server. Docker is the recommended deployment.

**Suggested Closure Comment:**
> Closing this request as Heimdall is a PHP/Laravel application that is best deployed via Docker.
>
> The LinuxServer.io team maintains an official Docker image that's regularly updated and easy to configure on Synology via Container Manager.
>
> Alternative: Consider using browser bookmarks or Synology's own application portal for similar dashboard functionality.

---

### #4769 - Lychee
| Field | Value |
|-------|-------|
| Created | Aug 2021 |
| Last Updated | Aug 2021 |
| 👍 Reactions | 0 |
| Comments | 1 |
| Upstream Stars | 4,073 |

**Reason:** Lychee is PHP/Laravel requiring web server and database. Docker deployment recommended.

**Suggested Closure Comment:**
> Closing this request as Lychee is a PHP/Laravel application requiring:
> - PHP 8.x runtime
> - Web server (nginx/Apache)
> - MySQL/MariaDB or PostgreSQL database
>
> Docker is the recommended deployment method. The official Docker image works well on Synology via Container Manager.
>
> Alternative: Synology Photos provides native photo management functionality.

---

### #6991 - Immich
| Field | Value |
|-------|-------|
| Created | Feb 2026 |
| Last Updated | Feb 2026 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | 93,882 |

**Reason:** Immich requires PostgreSQL, Redis, machine learning services, and GPU support. The complexity far exceeds what can be packaged as an SPK.

**Suggested Closure Comment:**
> Closing this request as Immich is an extremely complex application requiring:
> - PostgreSQL database with pgvector extension
> - Redis for caching
> - Node.js server
> - Machine learning microservice (Python/PyTorch)
> - GPU support for AI features
> - FFmpeg for video transcoding
>
> This architecture is fundamentally unsuited for SPK packaging. Docker Compose is the recommended deployment method and works well on Synology via Container Manager.
>
> See the official documentation: https://immich.app/docs/install/docker-compose

---

### #3299 - ZeroNet
| Field | Value |
|-------|-------|
| Created | Apr 2018 |
| Last Updated | Apr 2018 |
| 👍 Reactions | 0 |
| Comments | 0 |
| Upstream Stars | ~18k |

**Reason:** ZeroNet has had no significant development since 2018. The project appears abandoned with security concerns.

**Suggested Closure Comment:**
> Closing this request as ZeroNet has had no meaningful development activity since 2018. The project appears to be abandoned and has known security concerns.
>
> No community interest in this request since 2018.

---

## Requests to Keep Open (Active Interest or Feasible)

The following requests should remain open due to active community interest, feasibility, or existing PR work:

| Issue | Package | Reason to Keep Open |
|-------|---------|---------------------|
| #35 | Spotweb | Active upstream (Mar 2026), PHP possible |
| #2379 | Network UPS Tools | Feasible C package, NAS-relevant |
| #2390 | Anki Sync Server | Python possible, niche but feasible |
| #2490 | ZeroTier One | Active upstream, Go binary available |
| #3139 | Miniflux | Active upstream (8.7k stars), Go binary |
| #3360 | IPFS (Kubo) | Active (16k stars), Go binary feasible |
| #3815 | TimescaleDB | Active, though complex PostgreSQL extension |
| #3819 | UrBackup | **PR #5213 exists** - C++ cross-compile |
| #3871 | Neovim | Active, CLI tool feasible |
| #4237 | Bacula | Active, complex but possible |
| #4614 | MongoDB | Complex but has community interest |
| #4891 | Kimai | Active upstream, PHP possible |
| #4918 | gocryptfs | Active, Go binary feasible |
| #5369 | Prometheus | Very popular, Go binary, but large |
| #5392 | Calibre-web | Active, Python feasible (Kavita alternative exists) |
| #5406 | InfluxDB | **PR #5900 exists** - Popular time-series DB |
| #5437 | hyperfine | Simple Rust CLI tool, feasible |
| #5491 | fail2ban | Python, feasible and useful |
| #6069 | AdGuard Home | **PR #6077 exists - needs review!** |
| #6226 | Scrutiny | Go binary, feasible, no PR yet |
| #6321 | Matter Server | **PR #6481 exists** - Home automation |
| #6537 | Beszel | **PR #6566, #6940 exist** - Monitoring |
| #6716 | Forgejo | **PR #6993 exists** - Gitea fork |

---

## Action Summary

**Immediate Closures (28 issues):**
- Service discontinued: 1
- Upstream abandoned: 3
- Synology native exists: 4
- SynoCommunity alternative: 5
- Not suitable for SPK: 7
- Docker recommended: 8

**Existing PRs to Review:**
- #6077 (AdGuard Home) - `needs-review`
- #6993 (Forgejo) - new PR
- #6355 (ntfy) - `work-in-progress`
- #6481 (Matter Server) - `new-package`
- #6566 (Beszel) - `new-package`
- #6628 (Proxmox Backup) - `new-package`
- #5213 (UrBackup) - `new-package`
- #5900 (InfluxDB) - `new-package`

**Good Candidates for New Packages:**
- Scrutiny (#6226) - Go binary, S.M.A.R.T. monitoring
- gocryptfs (#4918) - Go binary, encrypted filesystem
- fail2ban (#5491) - Python, security tool
- Miniflux (#3139) - Go binary, RSS reader
- ZeroTier One (#2490) - Go binary, VPN
