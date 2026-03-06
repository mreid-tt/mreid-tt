# Packages Needing Updates (Revised)

*Generated: March 15, 2026*  
*Updated: March 16, 2026 - Re-evaluated against current master*

Packages in `spk/*` without SPK_VERS changes in the past 6 months that have upstream updates available.

## Critical Priority (Security/EOL)

| Package | Current | Upstream | Notes |
|---------|---------|----------|-------|
| dotnet-runtime | 6.0.36 | 8.0.24 | .NET 6 reached EOL Nov 2024, security risk |
| gnupg | 2.4.8 | 2.4.9+ | **PR #7003**: branch `gnupg-2.4.9` |
| stunnel | 5.60 | 5.77 | **PR #7004**: branch `stunnel-5.77` |

## High Priority (Major Version Gap)

| Package | Current | Upstream | Notes |
|---------|---------|----------|-------|
| minio | 2022.10.24 | 2025.10.15 | 3 years behind, many features/fixes |
| gpac | 2.2.1 | 26.02.0 | **PR #7005**: branch `gpac-26.02.0` |
| stockfish | 11 | 18 | **PR #7010**: branch `stockfish-16` (v16 with Node.js web GUI) |
| curaengine | 2.1.3 | 2.7.0 | 3D printing slicer |
| ffmpeg6 | 6.0.1 | 6.1.4 | Point release, codecs/bug fixes |
| ffmpeg5 | 5.1.6 | 5.1.8 | Point release |
| dnscrypt-proxy | 2.0.44 | 2.1.15 | **PR #6985**: branch `dnscrypt-proxy-2.1.15` |
| erlang | 25.3.2.5 | 26.2.5.16 | **PR #6886**: branch `erlang-26.2.5.16` |
| ejabberd | 23.10 | 25.10 | Awaiting Erlang merge (dependency) |
| jellyfin | 10.11.6 | 10.11.6 | ✅ Up to date |

## Medium Priority (Multiple Minor Versions)

| Package | Current | Upstream | Notes |
|---------|---------|----------|-------|
| mercurial | 7.0 | 7.2 | Version control |
| ombi | 4.47.1 | 4.53.4 | Media request manager |
| monit | 5.34.4 | 5.35.2 | System monitoring |
| monitoring-plugins | 2.3.1 | 2.4.0 | Nagios/Icinga plugins |

## Low Priority (Patch Versions)

| Package | Current | Upstream | Notes |
|---------|---------|----------|-------|
| rclone | 1.73.0 | 1.73.1 | Cloud sync, patch version |
| syncthing | 2.0.13 | 2.0.15 | File sync, minor version |
| darkstat | 3.0.721 | 3.0.722 | Network stats |


## Framework Improvements (PRs Ready)

| Branch | Description |
|--------|-------------|
| `framework-fix-posix-compliance` | **PR #7002**: Fix POSIX compliance issues in start-stop-status script |
| `standardized-boolean-parsing` | **PR #6897**: Add standardized boolean parsing helper function |
| `docs-migration` | **PR #6972**: MkDocs-based documentation with wiki migration |

## Up to Date

| Package | Version |
|---------|--------|
| aria2 | 1.37.0 |
| transmission | 4.1.1 |
| rdiff-backup | 2.2.6 |
| mosh | 1.4.0 |
| ruby | 3.4.5 |
| sickchill | 20240301 |
| jellyfin | 10.11.6 |

## Date-Based Packages - Detailed Analysis

These packages use `SPK_VERS = $(shell date +%Y%m%d)` and clone from git at build time.

### Abandoned / Archived (Recommend Deprecation)

| Package | spk Source | Last Upstream Commit | Status |
|---------|-----------|---------------------|--------|
| couchpotatoserver | github.com/CouchPotato/CouchPotatoServer | Aug 2021 | **Archived** - Repository archived, no commits since 2021 |
| couchpotatoserver-custom | Various forks | Varies | **Deprecated** - Main project archived |
| maraschino | github.com/mrkipling/maraschino | Sep 2017 | **Abandoned** - Last commit ~9 years ago |
| mylar | github.com/evilhero/mylar | Unknown | **Superseded** by mylar3 (v0.8.3 released Aug 2025) |
| nzbmegasearch | github.com/pillone/usntssearch | Nov 2015 | **Abandoned** - Last commit ~11 years ago |
| htpcmanager | github.com/Hellowlol/HTPC-Manager | Feb 2019 | **Abandoned** - Last commit ~7 years ago |
| lazylibrarian | github.com/DobyTang/LazyLibrarian | Dec 2018 | **Abandoned** - Last commit ~7 years ago |
| nzbhydra | theotherp/nzbhydra v0.2.233 | Apr 2020 | **Superseded** by nzbhydra2 (v8.5.1 released Feb 2026) |
| sickbeard-custom | Various forks | Varies | **Superseded** by SickChill (already in repo) |
| sickrage | sickrage.ca | Unknown | **Superseded** by SickChill (already in repo) |

### Active Packages with Date-Based SPK_VERS (Cross Dependencies Have Proper Versions)

These packages use date-based SPK_VERS but have properly versioned cross/* dependencies:

| Package | cross/* Version | Latest Upstream | Status | Notes |
|---------|-----------------|-----------------|--------|-------|
| prowlarr | 2.3.0.5236 | v2.3.2.5245 (prerelease) | Current | Only prerelease versions available upstream |
| lidarr | 3.1.0.4875 | v3.1.2.4902 (prerelease) | Current | Only prerelease versions available upstream |
| sonarr | 4.0.16.2944 | v4.0.16.2944 | ✅ Up to date | |
| sonarr3 | 3.0.9.1549 | v3.x EOL | Legacy | Consider deprecation, sonarr v4 is current |
| radarr | 6.0.4.10291 | v6.1.1.10317 (prerelease) | Current | Only prerelease versions available upstream |
| readarr | 0.4.16.2793 | v0.4.18.2805 (prerelease) | Current | Only prerelease versions available upstream |

### Packages That Download at Install Time

| Package | Method | Latest Upstream | Status |
|---------|--------|-----------------|--------|
| nzbget | Downloads `nzbget-latest-bin-linux.run` from nzbget.com at install | v26.0 (Feb 2026) | ✅ Always current - binary downloaded dynamically |
| headphones | Clones git at install | Active | Uses git clone |
| headphones-custom | Clones git at install | Various forks | Uses git clone |
| full-text-rss | Clones specific commit from bitbucket | v3.3 (Apr 2019 last commit) | **Stale** - Upstream inactive since 2019 |
| saltpad | Clones git at install | Unknown | Uses git clone |

## Summary of Date-Based Package Accuracy

| Package Type | Count | Status |
|--------------|-------|--------|
| Abandoned/Superseded | 10 | Recommend deprecation |
| Active with cross/* versions | 6 | Using proper versions in dependencies |
| Download at runtime | 3 | Self-updating (nzbget) or git clone |
| Stale but functional | 2 | full-text-rss, saltpad |

**Key Corrections from Initial Report:**
1. **nzbget** - Does NOT need version conversion; downloads latest binary dynamically at install time
2. **prowlarr, lidarr, radarr, readarr** - All use proper versions in cross/* dependencies; only prerelease versions available upstream so current versions are appropriate
3. **sonarr** - Already at latest stable version (v4.0.16.2944)
4. **CouchPotato** - Last commit was Aug 2021 (not Feb 2020), repository is officially archived

## Cannot Verify / Other

| Package | Notes |
|---------|-------|
| gateone | Unmaintained since 2017 |
| horde | Webmail, complex dependencies |
| jappix | XMPP client, unmaintained |
| plexivity | Plex stats, unmaintained |
| pyload | Downloader, limited development |
| squidguard | URL filter |
| umurmur | Mumble server |

## Recommendations

### Immediate Actions
1. **dotnet-runtime** - Upgrade to .NET 8 LTS (security critical)
2. **gnupg** - Update to 2.5.x series
3. **stunnel** - Update to 5.77

### Near-term Actions  
4. **minio** - Major update needed (3 years old)
5. **ffmpeg5/ffmpeg6** - Update to latest point releases
6. **gpac** - Evaluate new version scheme compatibility

### Deprecation Candidates (Upstream Abandoned >5 years)

| Package | Reason | Replacement |
|---------|--------|-------------|
| couchpotatoserver | Archived (last commit Aug 2021) | Radarr |
| maraschino | Abandoned Sep 2017 | Organizr, Heimdall |
| mylar | Superseded | mylar3 |
| nzbmegasearch | Abandoned Nov 2015 | Prowlarr, nzbhydra2 |
| htpcmanager | Abandoned Feb 2019 | Organizr, Heimdall |
| lazylibrarian | Abandoned Dec 2018 | Readarr |
| nzbhydra | Superseded (last update Apr 2020) | nzbhydra2 |
| sickbeard-custom | Multiple forks | SickChill (already in repo) |
| sickrage | Superseded | SickChill (already in repo) |
| gateone | Unmaintained 2017 | None (terminal gateway niche) |
| full-text-rss | Stale (last commit Apr 2019) | Consider removal or find alternative |
| sonarr3 | EOL (superseded by sonarr v4) | sonarr (v4, already in repo) |

### No Action Needed (Self-Updating)
- **nzbget** - Downloads latest binary at install time, always current

### Notes
- Most *arr packages (Sonarr, Radarr, Lidarr, Readarr, Prowlarr) use proper version numbers in cross/* dependencies
- These packages only have prerelease versions upstream, so current versions are appropriate
- Some packages (zsh, vim) use GitHub releases that don't match actual upstream versions
- tcl 9.0 is available but may have breaking changes from 8.6.x
