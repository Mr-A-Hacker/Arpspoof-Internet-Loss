# 🧪 Arpspoof Internet Loss (Educational Lab)

> ⚠️ **AUTHORIZED TESTING ONLY.** Use this project **only** on networks you own or where you have **explicit written permission** to test. ARP spoofing can disrupt connectivity and may be illegal without authorization.

## ✨ Overview

This repo provides a small lab workflow to:

1. 🔍 **Discover live hosts** on a subnet using `nmap` (`-sn`).
2. 🕸️ **Run ARP spoofing** with `arpspoof` (`dsniff`) from each discovered host toward the gateway (MITM-style lab setup), intended for **learning, detection practice, and defensive testing** in controlled environments.

The main entrypoint is `auto_arp_spoof_lab.py`, wrapped by the `down` helper script.

## 📁 Contents

- `auto_arp_spoof_lab.py` — scans the subnet, excludes your IP and the gateway (by default), enables IPv4 forwarding, then spawns one `arpspoof` process per target.
- `down` — convenience runner (must be run as root). Forwards all arguments to `auto_arp_spoof_lab.py`.
- `README.md` — this file.

## 🧰 Requirements

- 🐧 Linux (tested in lab environments)
- Installed tools:
  - `nmap`
  - `dsniff` (provides `arpspoof`)
- 🔐 Root privileges (`sudo`)
- 🏠 An authorized test network (isolated/lab recommended)

Example install (Debian/Ubuntu):

```bash
sudo apt update
sudo apt install -y nmap dsniff
```

## 🚀 Quick start

### Run from the project directory

```bash
cd /home/admin/projects/arp-lab-edu
```

**Auto-detect** interface/gateway/subnet (best effort), then start (you will be prompted unless `--yes` is used):

```bash
sudo ./down
```

**Non-interactive (lab only):**

```bash
sudo ./down --yes
```

### Explicit configuration (recommended)

```bash
sudo ./down \
  --iface wlan0 \
  --gateway 192.168.1.1 \
  --my-ip 192.168.1.50 \
  --target 192.168.1.0/24 \
  --yes
```

## 🛠️ Usage

```text
sudo ./down [options]
```

Options are passed through to `auto_arp_spoof_lab.py`:

| Option | Description |
|--------|-------------|
| `--iface IFACE` | Network interface (e.g. `wlan0`) |
| `--gateway GATEWAY` | Gateway/router IP |
| `--my-ip MY_IP` | Your IP (excluded from targets) |
| `--target CIDR` | Subnet to scan (e.g. `192.168.1.0/24`) |
| `--timeout SECONDS` | nmap timeout (default: `120`) |
| `--include-gateway` | Also include gateway as a spoof target (usually not desired) |
| `--yes` | Skip confirmation prompt |

Stop the attack processes with **Ctrl+C**. The script attempts to stop child `arpspoof` processes.

## 📝 Behavior notes

- IPv4 forwarding is enabled by writing to `/proc/sys/net/ipv4/ip_forward` (requires root). This helps packet relay in typical MITM lab setups.
- Discovered hosts are listed; targets exclude **your IP** and **gateway** by default.
- Each target runs: `arpspoof -i <iface> -t <target_ip> <gateway_ip>`.

## 🧯 Troubleshooting

- **`arpspoof not found`**: install `dsniff`.
- **`nmap not found`**: install `nmap`.
- **No subnet/interface/gateway detected**: pass `--iface`, `--gateway`, `--my-ip`, and `--target` explicitly.
- **No targets found**: ensure hosts are up, you are on the correct subnet/interface, and you did not exclude everything.

## ⚖️ Legal and safety

You are solely responsible for how you use this software. Unauthorized network interference is illegal in many jurisdictions and violates policies. Use only in labs you control or have written permission to test.

---

## ⭐ Follow for more

If you find this useful for learning, give the repo a **star** ⭐ and **follow** [@Mr-A-Hacker](https://github.com/Mr-A-Hacker) for more projects and labs. More content coming soon — stay tuned! 🚀
