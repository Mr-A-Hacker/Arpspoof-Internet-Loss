# arp-lab-edu (AUTHORIZED TESTING ONLY)

Educational lab script that:
1. Uses `nmap` to discover live hosts on a subnet.
2. Runs `arpspoof` (`dsniff`) toward each discovered host (except your IP and gateway by default) to perform ARP spoofing in a controlled/test lab.

## Requirements
- Linux, `nmap`, `dsniff` (`arpspoof`)
- Run as root (e.g. `sudo ...`)
- Only use on networks you **own** or have **explicit written permission** to test.

## Usage
Auto-detect interface/gateway/subnet (best effort):
```bash
sudo python3 auto_arp_spoof_lab.py --yes
```

Explicit:
```bash
sudo python3 auto_arp_spoof_lab.py --iface wlan0 --gateway 192.168.1.1 --my-ip 192.168.1.50 --target 192.168.1.0/24 --yes
```

Stop: `Ctrl+C` (script attempts to stop child `arpspoof` processes).

## Notes
- Enables IPv4 forwarding (`/proc/sys/net/ipv4/ip_forward=1`) to help packet relay during lab tests.
- This tool is for learning/defensive testing in isolated environments only.
