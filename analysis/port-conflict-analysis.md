# Port Conflict Analysis: SynoCommunity vs Synology

This analysis compares ports used by SynoCommunity packages against Synology system services to identify potential conflicts.

## Summary

| Severity | Count | Description |
|----------|-------|-------------|
| **Severe** | 3 | Affects DSM users, may require package port changes |
| **Moderate** | 2 | SRM (router) only, limited impact |
| **Low** | 2 | Expected overlaps on common ports (53, 80) |

## Severe Conflicts (DSM Impact)

These conflicts affect DSM NAS users and may require resolution:

### Port 3128: squidguard vs Proxy Server
- **SynoCommunity**: squidguard (HTTP proxy)
- **Synology**: Proxy Server package
- **Status**: Both are proxy services; if user installs Synology's Proxy Server, squidguard cannot use default port
- **Recommendation**: squidguard wiki/wizard should note this conflict

### Port 3689: OwnTone (forked-daapd) vs iTunes
- **SynoCommunity**: OwnTone (forked-daapd) - DAAP music server
- **Synology**: iTunes/DAAP service built into Audio Station
- **Status**: Same protocol (DAAP), same default port - by design
- **Recommendation**: No action needed; users should disable Audio Station's iTunes server if using OwnTone

### Port 8008: Matrix Synapse vs CardDAV Server
- **SynoCommunity**: Matrix Synapse (chat server)
- **Synology**: CardDAV Server (contacts sync)
- **Status**: Real conflict if both services are needed
- **Recommendation**: Matrix Synapse should consider an alternate default port (e.g., 8448 which is the Matrix federation port)

## Moderate Conflicts (SRM Router Only)

These only affect Synology Router Manager (SRM) users, not DSM NAS users:

### Port 5053: Couchpotatoserver Custom vs Safe Access (SRM)
- **SynoCommunity**: Couchpotatoserver Custom port
- **Synology**: Safe Access on SRM only
- **Status**: Already noted in wiki with warning ❗
- **Recommendation**: Wiki warning is sufficient

### Port 8000: Icecast vs Download Station (SRM)
- **SynoCommunity**: Icecast streaming server
- **Synology**: Download Station on SRM only
- **Status**: Already noted in wiki with warning ❗
- **Recommendation**: Wiki warning is sufficient

## Low Severity (Expected Overlaps)

### Port 53: Dnscrypt Proxy vs DNS
- **Status**: Expected; dnscrypt-proxy is a DNS replacement
- **Recommendation**: Package already handles this (uses 10053 if DHCP server enabled)

### Port 80: Multiple Web Apps vs HTTP
- **Status**: Expected; these use URL paths (/adminer, /cops, etc.) via WebStation
- **Recommendation**: No action needed; WebStation manages routing

## Recommendations

1. **Matrix Synapse**: Consider changing default port from 8008 to avoid CardDAV Server conflict. Port 8448 (Matrix federation) or 8108 are alternatives.

2. **Wiki Updates**: The wiki already documents the SRM conflicts (5053, 8000) with warnings. These are adequate.

3. **Documentation**: For severe conflicts, package descriptions or wizards should mention potential conflicts with Synology services.

## Port Availability Check

For new packages, avoid these port ranges:
- 5000-5010: DSM, Video Station, WebDAV
- 7400-7999: High Availability
- 9025-9040: Video Station
- 9900-9999: Surveillance Station, Synology Assistant

Recommended safe ranges for new packages:
- 8100-8199 (partially used)
- 8300-8499 (mostly available)
- 8600-8699 (available)
- 9100-9200 (partially used)
