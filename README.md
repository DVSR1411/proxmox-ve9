# dvsr1411/proxmox-ve9

Proxmox VE 9.1.1 (Debian 13 "trixie", kernel 6.17.2-1-pve) as a Vagrant box for VMware Workstation / Fusion (`vmware_desktop` provider).

| Item | Value |
|---|---|
| Box name | `dvsr1411/proxmox-ve9` |
| Version | `9.1.1` |
| Provider / arch | `vmware_desktop` / `amd64` |
| Firmware | BIOS |
| Disk | 40 GiB SATA (thin, ~4 GB used) |
| NIC | e1000e, `eth0` bridged into `vmbr0` (DHCP) |
| Defaults | 2 vCPU, 4096 MB RAM, nested virtualization on (`vhv.enable`) |
| Guest tools | open-vm-tools |
| Login | `vagrant` / `vagrant` (Vagrant insecure key, replaced on first `vagrant up`) |
| Web UI | `https://<vm-ip>:8006` |

## Requirements

- VMware Workstation 17+ (tested on 26.5.0) or Fusion
- Vagrant 2.4+ with the `vagrant-vmware-desktop` plugin and the Vagrant VMware Utility

## Use

```powershell
vagrant box add https://raw.githubusercontent.com/DVSR1411/proxmox-ve9/main/metadata.json
```

Or copy the `Vagrantfile` from this repo (4 vCPU, NAT + bridged static IP, extra 50 GB disk, `ssh-config` generation) and run:

```powershell
vagrant up --provider=vmware_desktop
ssh -F ssh-config proxmox
```

Settings are overridable without editing the file: `PVE_CPUS`, `PVE_MEMORY`, `PVE_NESTED`, `PVE_DATA_DISK`, `PVE_BRIDGE_IP`, `PVE_BRIDGE_MASK`.

## Nested virtualization on Windows hosts

If Hyper-V, WSL2, Windows Sandbox or Memory Integrity (VBS) is enabled, VMware runs on the Windows hypervisor and shows
"Virtualized Intel VT-x/EPT is not supported on this platform". Either disable the Windows hypervisor
(`bcdedit /set hypervisorlaunchtype off`, turn off Memory Integrity, reboot) or run with `PVE_NESTED=false`.
Without nested virtualization, LXC containers work normally and KVM guests need `qm set <vmid> --kvm 0` (software emulation, slow).

## Checksum

`dvsr1411-proxmox-ve9.box` SHA256: `21da017c7ec4b6415e27128ee808c8ef296999ddb3037a8a0b7411b31ffb893b`
