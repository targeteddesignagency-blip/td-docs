# BACKUP-STRATEGY.md — Targeted Design Agency

_Last updated: 2026-05-21_

## Three-Tier Backup Architecture

| Tier | Frequency | Target | Retention | Protects Against |
|------|-----------|--------|-----------|-----------------|
| **L1** | Every 30 min | 1TB SSD (primary), 58GB USB (fallback) | 30 days | Power outages, accidental deletes, file corruption |
| **L2** | Daily @ 03:00 | 1TB SSD (primary), 58GB USB (fallback) | 90 days | Total disk failure, catastrophic corruption |
| **L3** | Daily @ 05:00 | GitHub (private repo) | Indefinite | Physical theft, house fire, total disk failure |

## Drive Map

| Drive | Path | Size | Free | Role |
|-------|------|------|------|------|
| **1TB SSD** | `/media/nemesis/UBUNTU 24_0` | 938GB | ~887GB | **Primary backup target** |
| **58GB USB** | `/media/nemesis/USB321FD` | 58GB | ~27GB | Fallback backup target |
| **GitHub** | `targeted-design-agency-backup` | Unlimited | — | Off-site cloud |

## How to Restore

### From L1 (SSD Snapshot)
```bash
ls "/media/nemesis/UBUNTU 24_0/OpenClaw-Backup/snapshots/latest/"
rsync -av "/media/nemesis/UBUNTU 24_0/OpenClaw-Backup/snapshots/latest/workspace/" \
  /home/nemesis/.openclaw/workspace/
```

### From L2 (Daily Archive)
```bash
ls "/media/nemesis/UBUNTU 24_0/OpenClaw-Backup/daily/"
tar xzf "/media/nemesis/UBUNTU 24_0/OpenClaw-Backup/daily/workspace-YYYYMMDD.tar.gz" -C /home/nemesis/.openclaw/
```

### From L3 (GitHub)
```bash
git clone https://github.com/targeteddesignagency-blip/targeted-design-agency-backup.git
```

## Verification Commands
```bash
# Last backup run
tail -20 /home/nemesis/.openclaw/workspace/agency/operations/logs/backup.log

# SSD backup
ls -la "/media/nemesis/UBUNTU 24_0/OpenClaw-Backup/snapshots/latest/"

# GitHub
cd /home/nemesis/.openclaw/workspace && git log --oneline -3
```
