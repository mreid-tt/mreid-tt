# SynoCommunity Package Request Analysis

**Total Open Requests:** 133  
**Analysis Date:** March 2026

## Demand Scoring Methodology

Each request is scored based on:
- **👍 Reactions:** +1 per thumbs up
- **💬 Comments:** +0.5 per comment (indicates ongoing interest)
- **🔄 Recency:** +2 if updated in 2025-2026, +1 if 2023-2024
- **📋 Duplicates:** +3 per duplicate request found
- **⭐ Upstream Stars:** Bonus for highly popular upstream (>10k stars = +2, >25k = +3)

---

## 🔧 Existing PR Status Summary

| Package | PR # | State | Author | Status | Created | Updated |
|---------|------|-------|--------|--------|---------|----------|
| AdGuard Home | [#6077](https://github.com/SynoCommunity/spksrc/pull/6077) | **Open** | publicarray | `needs-review` | Apr 2024 | Feb 2026 |
| ntfy | [#6355](https://github.com/SynoCommunity/spksrc/pull/6355) | **Open** | hgy59 | `work-in-progress` | Dec 2024 | Jan 2026 |
| Beszel Agent | [#6940](https://github.com/SynoCommunity/spksrc/pull/6940) | **Open** | not-first | (none) | Feb 2026 | Feb 2026 |
| Beszel Hub+Agent | [#6566](https://github.com/SynoCommunity/spksrc/pull/6566) | **Open** | hgy59 | `new-package` | May 2025 | Feb 2026 |
| Forgejo | [#6993](https://github.com/SynoCommunity/spksrc/pull/6993) | **Open** | nhymxu | (none) | Feb 2026 | Feb 2026 |
| Proxmox Backup | [#6628](https://github.com/SynoCommunity/spksrc/pull/6628) | **Open** | hgy59 | `new-package` | Jun 2025 | Feb 2026 |
| Matter Server | [#6481](https://github.com/SynoCommunity/spksrc/pull/6481) | **Open** | hgy59 | `new-package` | Mar 2025 | Jan 2026 |
| WireGuard | [#3646](https://github.com/SynoCommunity/spksrc/pull/3646) | **Open** | publicarray | `help-wanted`, `WIP` | Mar 2019 | Aug 2025 |

---

## 📊 Upstream Package Suitability Matrix

| Package | Language | License | Stars | Last Push | Binary Size | Arch Support | Dependencies | Existing PR |
|---------|----------|---------|-------|-----------|-------------|--------------|---------------|-------------|
| Pi-hole | Shell | Custom | 55,941 | Mar 2026 | N/A | N/A | dnsmasq, PHP, lighttpd, sqlite | ❌ None |
| Immich | TypeScript | AGPL-3.0 | 93,882 | Mar 2026 | N/A | N/A | Node, PostgreSQL, Redis, ML | ❌ None (request: #6991) |
| Uptime Kuma | TypeScript | MIT | 83,469 | Mar 2026 | ~200MB | amd64, arm64, armv7 | Node.js | ⏳ #6957 (WIP) |
| AdGuard Home | Go | GPL-3.0 | 32,855 | Mar 2026 | ~11MB | amd64, arm64, armv5-7, 386 | None (static) | ✅ #6077 (needs-review) |
| ntfy | Go | Apache-2.0 | 29,020 | Mar 2026 | ~28MB | amd64, arm64, armv6-7 | None (static) | ⏳ #6355 (WIP) |
| Beszel | Go | MIT | 19,714 | Mar 2026 | **~3MB** | amd64, arm64, armv6, mips64 | None (static) | ⏳ #6940, #6566 |
| Nomad | Go | BSL | 16,241 | Mar 2026 | ~100MB | amd64, arm64, armv7 | None (static) | ❌ None |
| Scrutiny | Go | MIT | 7,454 | Mar 2026 | ~15MB | amd64, arm64, armv7 | smartmontools | ❌ None |
| Forgejo | Go | MIT | ~3,800 | Mar 2026 | ~60MB | amd64, arm64, armv6-7 | Git | ✅ #6993 (new) |
| WireGuard | Go | MIT | 4,059 | May 2025 | ~3MB | Userspace only | Kernel TUN/TAP | ⚠️ #3646 (stalled 7yr) |
| collectd | C | MIT | 3,346 | Dec 2025 | ~2MB | Cross-compile | Various plugins | ❌ None |
| Icinga 2 | C++ | GPL-3.0 | 2,179 | Mar 2026 | ~50MB | Cross-compile | Boost, OpenSSL | ❌ None |

---

## 🔥 Top Demand Requests (Ranked by Score)

### #1: Pi-hole (DNS Ad Blocker)
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#2501](https://github.com/SynoCommunity/spksrc/issues/2501) | Language | Shell |
| 👍 Reactions | **23** | License | Custom |
| 💬 Comments | 16 | Stars | 55,778 |
| Created | Oct 2016 | Last Push | Mar 2026 |
| Last Updated | May 2023 | Open Issues | 58 |
| Duplicate Issues | #5761, #2983 (closed) | Binary Available | ❌ No |
| **Demand Score** | **~38** | **Existing PR** | ❌ None |

**Feasibility:** ❌ Very Complex
- Pi-hole requires dnsmasq, lighttpd/nginx, PHP, sqlite
- Network conflict risk with Synology's own DNS services
- Better suited for Docker or dedicated hardware
- No pre-built binaries - requires full stack deployment

---

### #2: AdGuard Home
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#6069](https://github.com/SynoCommunity/spksrc/issues/6069) | Language | Go |
| 👍 Reactions | 2 | License | GPL-3.0 |
| 💬 Comments | 6 | Stars | 32,658 |
| Created | Apr 2024 | Last Push | Mar 2026 |
| Last Updated | Feb 2026 | Open Issues | ~1,300 |
| Duplicate Issues | None | Binary Available | ✅ Yes |
| **Demand Score** | **~12** | **Existing PR** | ✅ [#6077](https://github.com/SynoCommunity/spksrc/pull/6077) |

**PR Status:** Open since Apr 2024, `needs-review`, author: publicarray, mergeable: clean

**Feasibility:** ✅ PR Already Exists!
- Single Go binary ~11MB (compressed tarball)
- Pre-built binaries for: amd64, arm64, armv5, armv6, armv7, 386
- Port conflicts with DNS (53) may require configuration
- **Action:** Review and help merge existing PR #6077

---

### #3: WireGuard VPN
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#3690](https://github.com/SynoCommunity/spksrc/issues/3690) | Language | Go |
| 👍 Reactions | 4 | License | MIT |
| 💬 Comments | 7 | Stars | 4,059 |
| Created | Apr 2019 | Last Push | May 2025 |
| Last Updated | Aug 2025 | Open Issues | 24 |
| Duplicate Issues | None | Binary Available | ⚠️ Userspace only |
| **Demand Score** | **~15** | **Existing PR** | ⚠️ [#3646](https://github.com/SynoCommunity/spksrc/pull/3646) |

**PR Status:** Open since Mar 2019 (6 years!), `help-wanted`, `kernel-modules`, stalled

**Feasibility:** ❌ Very Complex
- Requires kernel modules OR userspace wireguard-go
- PR #3646 stalled - tagged `help-wanted`, `kernel-modules`
- Each DSM/architecture needs separate kernel module builds
- Synology may add native support eventually

---

### #4: Zabbix Agent
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#1514](https://github.com/SynoCommunity/spksrc/issues/1514) | Language | C/Go |
| 👍 Reactions | 0 | License | AGPL-3.0 |
| 💬 Comments | **28** | Stars | 5,666 |
| Created | Feb 2015 | Last Push | Feb 2026 |
| Last Updated | Dec 2025 | Open Issues | 93 |
| Duplicate Issues | None | Binary Available | ⚠️ deb/rpm only |
| **Demand Score** | **~17** | **Existing PR** | ⏳ [#6417](https://github.com/SynoCommunity/spksrc/pull/6417) |

**PR Status:** Open since Jan 2025, author: hgy59, mergeable: clean

**Feasibility:** ⏳ PR In Progress
- C-based agent, cross-compiles
- 11 years of demand (longest-running request!)
- **Action:** Monitor/help PR #6417

---

### #5: PeerTube
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#3641](https://github.com/SynoCommunity/spksrc/issues/3641) | Language | TypeScript |
| 👍 Reactions | 6 | License | AGPL-3.0 |
| 💬 Comments | 1 | Stars | 14,521 |
| Created | Feb 2019 | Last Push | Feb 2026 |
| Last Updated | Sep 2021 | Open Issues | 693 |
| Duplicate Issues | None | Binary Available | ❌ No |
| **Demand Score** | **~10** | **Existing PR** | ❌ None |

**Feasibility:** ❌ Very Complex
- Node.js + PostgreSQL + Redis + FFmpeg
- Heavy resource requirements, video transcoding is CPU-intensive
- Better suited for Docker/dedicated server

---

### #6: collectd
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#1387](https://github.com/SynoCommunity/spksrc/issues/1387) | Language | C |
| 👍 Reactions | 5 | License | MIT |
| 💬 Comments | 2 | Stars | 3,346 |
| Created | Dec 2014 | Last Push | Dec 2025 |
| Last Updated | Nov 2023 | Open Issues | 777 |
| Related PR | #3860 (closed - Syno-CLI Monitor) | Binary Available | ❌ No |
| **Demand Score** | **~9** | **Existing PR** | ❌ #3860 closed |

**Feasibility:** ✅ Moderate
- C-based, cross-compiles well
- Many optional plugins may complicate builds
- Previous attempt via #3860 was closed

---

### #7: ArchiveBox
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#3640](https://github.com/SynoCommunity/spksrc/issues/3640) | Language | Python |
| 👍 Reactions | 3 | License | MIT |
| 💬 Comments | 2 | Stars | 26,877 |
| Created | Feb 2019 | Last Push | Feb 2026 |
| Last Updated | Jan 2025 | Open Issues | 207 |
| Duplicate Issues | None | Binary Available | ❌ No |
| **Demand Score** | **~10** | **Existing PR** | ❌ None |

**Feasibility:** ⚠️ Medium-Complex
- Python application with many dependencies
- Requires Chrome/Chromium for full functionality
- No existing PR attempts

---

### #8: Beszel (System Monitoring)
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#6537](https://github.com/SynoCommunity/spksrc/issues/6537) | Language | Go |
| 👍 Reactions | 0 | License | MIT |
| 💬 Comments | 3 | Stars | 19,490 |
| Created | Apr 2025 | Last Push | Feb 2026 |
| Last Updated | May 2025 | Open Issues | 206 |
| Duplicate Issues | None | Binary Available | ✅ Yes |
| **Demand Score** | **~7** | **Existing PR** | ⏳ [#6940](https://github.com/SynoCommunity/spksrc/pull/6940), [#6566](https://github.com/SynoCommunity/spksrc/pull/6566) |

**PR Status:** Two competing PRs!
- #6940 (Feb 2026, not-first) - Agent only, newest
- #6566 (May 2025, hgy59) - Hub + Agent, more comprehensive

**Feasibility:** ⏳ PRs In Progress
- Go binary, **only ~3MB** (very small!)
- **Action:** Review and help merge one of the existing PRs

---

### #9: ntfy (Push Notifications)
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#5558](https://github.com/SynoCommunity/spksrc/issues/5558) | Language | Go |
| 👍 Reactions | 0 | License | Apache-2.0 |
| 💬 Comments | 4 | Stars | 28,851 |
| Created | Jan 2023 | Last Push | Feb 2026 |
| Last Updated | Jun 2025 | Open Issues | 319 |
| Duplicate Issues | None | Binary Available | ✅ Yes |
| **Demand Score** | **~8** | **Existing PR** | ⏳ [#6355](https://github.com/SynoCommunity/spksrc/pull/6355) |

**PR Status:** Open since Dec 2024, `work-in-progress`, author: hgy59

**Feasibility:** ⏳ PR In Progress
- Single Go binary ~28MB
- Pre-built binaries for multiple architectures
- **Action:** Monitor/help WIP PR #6355

---

### #10: Scrutiny (S.M.A.R.T. Monitoring)
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#6226](https://github.com/SynoCommunity/spksrc/issues/6226) | Language | Go |
| 👍 Reactions | 0 | License | MIT |
| 💬 Comments | 5 | Stars | 7,410 |
| Created | Sep 2024 | Last Push | Feb 2026 |
| Last Updated | Jun 2025 | Open Issues | 61 |
| Duplicate Issues | None | Binary Available | ✅ Yes |
| **Demand Score** | **~7** | **Existing PR** | ❌ None |

**Feasibility:** ⚠️ Medium
- Go binary + web UI (~15MB)
- Requires smartmontools (may conflict with DSM)
- **No existing PR - opportunity for new contribution**

---

### #11: Autobrr
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#6433](https://github.com/SynoCommunity/spksrc/issues/6433) | Language | Go |
| 👍 Reactions | 0 | License | GPL-2.0 |
| 💬 Comments | 4 | Stars | 2,492 |
| Created | Jan 2025 | Last Push | Feb 2026 |
| Last Updated | Aug 2025 | Open Issues | 36 |
| Duplicate Issues | None | Binary Available | ✅ Yes |
| **Demand Score** | **~6** | **Existing PR** | ❌ [#6679](https://github.com/SynoCommunity/spksrc/pull/6679) (closed) |

**PR Status:** #6679 was closed (Jan 2026) - need to investigate why

**Feasibility:** ⚠️ Medium (previous attempt closed)
- Single Go binary ~20MB
- Complements existing *arr packages
- **Action:** Review why #6679 was closed before attempting

---

### #12: Proxmox Backup Client
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#6308](https://github.com/SynoCommunity/spksrc/issues/6308) | Language | Rust |
| 👍 Reactions | 2 | License | AGPL-3.0 |
| 💬 Comments | 10 | Stars | ~200 |
| Created | Nov 2024 | Last Push | Jun 2024 |
| Last Updated | Jul 2025 | Open Issues | Unknown |
| Duplicate Issues | None | Binary Available | ❌ No |
| **Demand Score** | **~10** | **Existing PR** | ⏳ [#6628](https://github.com/SynoCommunity/spksrc/pull/6628) |

**PR Status:** Open since Jun 2025, author: hgy59, mergeable: clean

**Feasibility:** ⏳ PR In Progress
- Rust binary, cross-compilation required
- Niche use case (Proxmox users only)
- **Action:** Monitor/help PR #6628

---

### #13: Nomad (HashiCorp)
| Demand Metric | Value | Upstream Metric | Value |
|---------------|-------|-----------------|-------|
| Issue | [#5397](https://github.com/SynoCommunity/spksrc/issues/5397) | Language | Go |
| 👍 Reactions | 2 | License | BSL |
| 💬 Comments | 5 | Stars | 16,211 |
| Created | Aug 2022 | Last Push | Feb 2026 |
| Last Updated | Aug 2025 | Open Issues | 1,664 |
| Duplicate Issues | None | Binary Available | ⚠️ zip only |
| **Demand Score** | **~10** | **Existing PR** | ❌ None |

**Feasibility:** ⚠️ Medium
- Single Go binary (~100MB - large!)
- ⚠️ License changed to BSL (not fully open source)
- **No existing PR - but license may be concern**

---

## 📊 Summary by Status

### ✅ PRs Ready for Review (Help Merge!)
| Package | PR # | Status | Author | Action Needed |
|---------|------|--------|--------|---------------|
| **AdGuard Home** | [#6077](https://github.com/SynoCommunity/spksrc/pull/6077) | `needs-review` | publicarray | **Review and test** |
| **Forgejo** | [#6993](https://github.com/SynoCommunity/spksrc/pull/6993) | (new) | nhymxu | **Review - Gitea fork** |

### ⏳ PRs In Progress (Monitor/Contribute)
| Package | PR # | Status | Author | Notes |
|---------|------|--------|--------|-------|
| ntfy | [#6355](https://github.com/SynoCommunity/spksrc/pull/6355) | `work-in-progress` | hgy59 | Dec 2024 |
| Beszel | [#6940](https://github.com/SynoCommunity/spksrc/pull/6940) | (new) | not-first | Feb 2026, agent only |
| Beszel | [#6566](https://github.com/SynoCommunity/spksrc/pull/6566) | `new-package` | hgy59 | May 2025, hub+agent |
| Matter Server | [#6481](https://github.com/SynoCommunity/spksrc/pull/6481) | `new-package` | hgy59 | Home automation |
| Proxmox Backup | [#6628](https://github.com/SynoCommunity/spksrc/pull/6628) | `new-package` | hgy59 | Jun 2025 |
| UrBackup | [#5213](https://github.com/SynoCommunity/spksrc/pull/5213) | `new-package` | hgy59 | Backup solution |
| Subversion | [#5296](https://github.com/SynoCommunity/spksrc/pull/5296) | `new-package` | hgy59 | Version control |

### ⚠️ Stalled PRs (Need Help)
| Package | PR # | Status | Age | Notes |
|---------|------|--------|-----|-------|
| WireGuard | [#3646](https://github.com/SynoCommunity/spksrc/pull/3646) | `help-wanted` | **7 years** | Kernel modules needed |
| LXC | [#4555](https://github.com/SynoCommunity/spksrc/pull/4555) | `kernel-modules` | **5 years** | Needs kernel work |
| cryptsetup | [#5672](https://github.com/SynoCommunity/spksrc/pull/5672) | `kernel-modules` | **3 years** | dm-crypt support |

### 🆕 No Existing PR (New Contribution Opportunities)
| Package | Score | Feasibility | Notes |
|---------|-------|-------------|-------|
| **Scrutiny** | 7 | ✅ Good | S.M.A.R.T. monitoring, Go binary |
| fail2ban | 5 | ✅ Good | Python, security tool |
| collectd | 9 | ✅ Good | C cross-compile |
| Nomad | 10 | ⚠️ Medium | Large binary (~100MB), BSL license |
| Pi-hole | 38 | ❌ Docker | Complex multi-component stack |
| Immich | N/A | ❌ Docker | ML/GPU dependencies, very complex |

---

## 📈 Recommendations

**Immediate Actions (Help Existing PRs):**
1. **Review PR #6077 (AdGuard Home)** - Ready for review, popular package
2. **Review PR #6993 (Forgejo)** - New Gitea fork, active community
3. **Monitor PR #6355 (ntfy)** - WIP by active maintainer hgy59
4. **Review competing Beszel PRs** - Decide between #6940 and #6566

**New Contributions (No Existing PR):**
1. **Scrutiny** - Good candidate, Go binary with pre-built releases
2. **collectd** - Long-standing request, C cross-compile feasible
3. **fail2ban** - Python, security tool, commonly requested

**Leave to Docker:**
- Pi-hole, Immich, PeerTube, ArchiveBox - too complex for SPK format
- WireGuard - PR #3646 stalled for 7 years, needs kernel work
