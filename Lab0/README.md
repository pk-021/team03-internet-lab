# Lab Setup: Team03 (`team03.bct.lab`)

Minimal setup and usage guide for VM1 (`ns1`) and VM2 (`ns2`) in VirtualBox.

## Network Architecture

Both VMs must be **Powered Off** when changing VirtualBox network adapters.

| Adapter | Interface | VirtualBox Mode | Purpose |
| :--- | :--- | :--- | :--- |
| **Adapter 1** | `enp0s3` | **NAT** | Internet access (`10.0.2.x` via DHCP) |
| **Adapter 2** | `enp0s8` | **Host-only Adapter** (`VirtualBox Host-Only Ethernet Adapter`) | Static VM-to-VM and Laptop-to-VM SSH (`192.168.56.x`) |

### IP Assignments

| VM | Hostname | Static IPv4 (`enp0s8`) | Static IPv6 (`enp0s8`) |
| :--- | :--- | :--- | :--- |
| **VM1** | `ns1.team03.bct.lab` | `192.168.56.10/24`, `.20/24`, `.30/24` | `2001:db8:56::10/64`, `::20/64`, `::30/64` |
| **VM2** | `ns2.team03.bct.lab` | `192.168.56.11/24` | `2001:db8:56::11/64` |

---

## Netplan Configuration (`/etc/netplan/01-lab.yaml`)

> **Note:** If another `.yaml` file exists in `/etc/netplan/` (e.g., `50-cloud-init.yaml`), disable it with:
> `sudo mv /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak`

### VM1 (`ns1`)
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.56.10/24
        - 192.168.56.20/24
        - 192.168.56.30/24
        - 2001:db8:56::10/64
        - 2001:db8:56::20/64
        - 2001:db8:56::30/64
      nameservers:
        addresses: [192.168.56.10, 2001:db8:56::10]
        search: [team03.bct.lab]
```

### VM2 (`ns2`)
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.56.11/24
        - 2001:db8:56::11/64
      nameservers:
        addresses: [192.168.56.10, 2001:db8:56::10]
        search: [team03.bct.lab]
```

Apply on either VM:
```bash
sudo chmod 600 /etc/netplan/01-lab.yaml
sudo netplan try
```

---

## Running & SSH Access

Start both VMs in VirtualBox, then open two terminal tabs on your laptop (Windows PowerShell / Command Prompt):

```bash
# Tab 1 - VM1 (ns1)
ssh pawan@192.168.56.10

# Tab 2 - VM2 (ns2)
ssh pawan@192.168.56.11
```

### Ports Reference

| Service / Rule | Protocol | Port | Notes |
| :--- | :--- | :--- | :--- |
| **SSH (Host-only)** | TCP | `22` | Default SSH port on `192.168.56.10` / `.11` |
| **NAT Port Forward (Optional/Temp)** | TCP | `2222` → `22` | VM1 fallback (`ssh -p 2222 pawan@127.0.0.1`) |
| **NAT Port Forward (Optional/Temp)** | TCP | `2223` → `22` | VM2 fallback (`ssh -p 2223 pawan@127.0.0.1`) |

To close SSH if needed:
- **Remove NAT forward:** VirtualBox → VM Settings → Network → Adapter 1 → Advanced → Port Forwarding → delete rule.
- **Block in firewall:** `sudo ufw delete allow OpenSSH`
- **Disable service:** `sudo systemctl disable --now ssh`

---

## Quick Verification

```bash
# Check interfaces (expect enp0s3 = 10.0.2.x, enp0s8 = 192.168.56.x)
ip -br a

# From VM2, verify connectivity to VM1
ping -c 2 192.168.56.10
```

## Optional: Windows `hosts` File

To use domain names instead of IPs on Windows, open Notepad as **Administrator**, edit `C:\Windows\System32\drivers\etc\hosts`, and add:

```text
192.168.56.10  ns1.team03.bct.lab
192.168.56.11  ns2.team03.bct.lab
```