# Infrastructure

## Hypervisor

- **Host**: Proxmox VE 9.2.3
- **Motherboard**: ASUS TUF Z370-PLUS
- **CPU**: Intel i7-8700K
- **RAM**: 32GB Patriot DDR4-3200 (2x16GB CL16 1.35v)
- **Firewall**: OPNsense on Lanner NCA-15155

## Storage

- **Root**: nvme0n1 (LVM-Thin: pve-root, pve-swap, pve-data)
- **VM Storage**: sdc (223G ext4), sdf (119G ext4)
- **Data Pass-through**: 
  - sda (931G ext4)
  - sdb (931G ZFS "anime")
  - sdd (7.3T ZFS "movies")
  - sdg (3.6T ZFS "tv")
  - sdh (931G ext4 "silo2")

## Network

- **WAN**: AT&T Fiber 1 Gbps
- **VLANs**: WAN, LAN (192.168.10.x), OFFICE (192.168.20.x), WIFI (192.168.30.x), IOT (192.168.40.x)
