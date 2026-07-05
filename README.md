<div align="center">

# 🔒 Secure Multi-Site Enterprise Network — Cisco ASA IPsec VPN

**Site-to-Site IKEv2 VPN over an untrusted ISP · Zone-based firewall · DMZ · NAT · Hardening**

![Cisco ASA](https://img.shields.io/badge/Cisco-ASAv-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![GNS3](https://img.shields.io/badge/Lab-GNS3-2ECC71?style=flat-square)
![VPN](https://img.shields.io/badge/VPN-IKEv2%20%2F%20ESP%20AES--256-orange?style=flat-square)
![Status](https://img.shields.io/badge/Build-Verified-brightgreen?style=flat-square)

</div>

---

## Overview

A two-site enterprise network built in GNS3 and secured end-to-end with Cisco ASAv firewalls. **HQ (New York)** and a **branch office (Colorado)** connect across an untrusted ISP core and are joined by an encrypted **site-to-site IPsec VPN (IKEv2)**. Each site enforces a zone-based security policy, HQ publishes a server in a **DMZ**, and both firewalls are hardened for management.

The guide is fully self-contained — every configuration, the expected verification output, and a troubleshooting playbook are included, so it can be read and reproduced without running the lab.

## Topology

```
   HQ - NEW YORK              ISP CORE            BRANCH - COLORADO
 +----------------+       +--------------+       +-------------------+
 R1 - SW1 - R2 ---+  ...  |  R3 == R5    |  ...  | R6 - ASAV-2 - PC1
 172.16.10.0/24   |       |  8.8.8.0/30  |       |            \ PC2
      [ASAV-1]----+       | (untrusted)  +-------+   29.65.100.0/28
  inside|outside|dmz          internet            inside 29.65.100.1
        |
      [DMZ] R4 · 10.10.10.0/28

 172.16.10.0/24  <====  IPsec VPN (IKEv2, ESP/AES-256)  ====>  29.65.100.0/28
```

## Skills Demonstrated

- **Site-to-site IPsec VPN (IKEv2)** between two firewalls over a public ISP
- **Zone-based firewall policy** (inside / outside / DMZ) with explicit allow/deny intent
- **NAT** — dynamic PAT for internet, static NAT to publish a DMZ server, and NAT exemption for VPN traffic
- **Routing** across an ISP core with clean public/private addressing
- **Hardening & verification** via `packet-tracer` and crypto SA inspection

## VPN Parameters

| Phase | Encryption | Integrity | DH / PRF | Lifetime |
|---|---|---|---|---|
| **IKEv2 (P1)** | AES-256 | SHA-256 | Group 14 / SHA-256 | 86400s (PSK) |
| **IPsec (P2)** | ESP / AES-256 | SHA-256 | Tunnel mode | 3600s |

**Protected selectors:** `172.16.10.0/24` ⇄ `29.65.100.0/28`

## Proof It Works

The tunnel comes up healthy with counters climbing in **both** directions, and the DMZ isolation policy is enforced — a compromised DMZ host **cannot** pivot to the internal LAN:

```
ASAV-1# packet-tracer input dmz tcp 10.10.10.10 1025 172.16.10.10 445
Phase: 2  Type: ACCESS-LIST  Result: DROP
Drop-reason: (acl-drop) Flow is denied by configured rule
```

A clean `DROP` naming the exact ACL line is the definitive proof the zone policy holds.

## Repo Contents

```
secure-multisite-asa-vpn/
├── README.md                              # this file
├── Secure-MultiSite-ASA-VPN-Lab-Guide.pdf # full guide (configs + output + troubleshooting)
├── configs/                               # per-device config blocks (paste in build order)
└── docs/
    ├── topology.png
    └── verification-notes.md
```

## Notes

- **Lab environment only.** All addresses are documentation/RFC-5737 & RFC-1918 ranges.
- Credentials and PSKs shown are **placeholders** — never reuse them in production.
- Production hardening path: certificate-based IKEv2 over PSK, plus PFS.

---

<div align="center">

*Built and verified in GNS3 · Cisco ASAv · IKEv2 / ESP-AES-256*

</div>
