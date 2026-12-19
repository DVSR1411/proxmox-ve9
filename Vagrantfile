# Proxmox VE 9.1.1 on VMware Workstation (vmware_desktop provider)
#
# Every setting can be overridden per run without editing this file, e.g.:
#   $env:PVE_MEMORY = "8192"; vagrant reload
#   $env:PVE_NESTED = "false"; vagrant up      # while Windows hypervisor (Hyper-V/VBS) is on
#
# Box: dvsr1411/proxmox-ve9 9.1.1. Box defaults: 2 vCPU, 4096 MB, nested on.

CPUS        = ENV.fetch("PVE_CPUS", "4")
MEMORY_MB   = ENV.fetch("PVE_MEMORY", "4096")      # raise to e.g. 8192 or 11264 if the host has enough free RAM
NESTED      = ENV.fetch("PVE_NESTED", "true") == "true"
DATA_DISK   = ENV.fetch("PVE_DATA_DISK", "50GB")
BRIDGE_IP   = ENV.fetch("PVE_BRIDGE_IP", "192.168.1.200")  # must be an unused address on your LAN
BRIDGE_MASK = ENV.fetch("PVE_BRIDGE_MASK", "255.255.255.0")
SSH_CONFIG  = File.join(__dir__, "ssh-config")

Vagrant.configure("2") do |config|
  config.vm.define "proxmox" do |pve|
    pve.vm.box = "dvsr1411/proxmox-ve9"
    pve.vm.box_version = "9.1.1"
    pve.vm.box_url = "https://raw.githubusercontent.com/DVSR1411/proxmox-ve9/main/metadata.json"
    pve.vm.box_check_update = false

    # Do NOT set vm.hostname: the Proxmox node name is "pve" and renaming it
    # breaks pve-cluster (/etc/pve/nodes/<name>).

    # No HGFS shared folders in the Proxmox guest.
    pve.vm.synced_folder ".", "/vagrant", disabled: true

    # Adapter 1 (eth0 -> vmbr0): VMware NAT, DHCP. Vagrant manages SSH over this one.
    # Adapter 2 (eth1): bridged to the physical LAN with a static IP.
    pve.vm.network "public_network", ip: BRIDGE_IP, netmask: BRIDGE_MASK

    # Additional data disk (use it in Proxmox as LVM-thin/ZFS/directory storage).
    pve.vm.disk :disk, name: "pve-data", size: DATA_DISK

    pve.vm.provider "vmware_desktop" do |v|
      v.gui = true                 # lets you answer the VT-x/EPT prompt if it appears
      v.linked_clone = false
      v.vmx["numvcpus"]             = CPUS
      v.vmx["cpuid.coresPerSocket"] = CPUS
      v.vmx["memsize"]              = MEMORY_MB
      v.vmx["vhv.enable"]           = NESTED ? "TRUE" : "FALSE"
      v.vmx["ethernet1.virtualDev"] = "e1000e"
    end

    # Write ./ssh-config (same content as `vagrant ssh-config proxmox`) after up/reload.
    pve.trigger.after [:up, :reload, :provision] do |t|
      t.name = "Generate ssh-config"
      t.ruby do |env, machine|
        info = machine.ssh_info
        if info
          keys = Array(info[:private_key_path]).map { |k| "  IdentityFile \"#{k.tr('\\', '/')}\"" }
          File.write(SSH_CONFIG, <<~CFG)
            Host proxmox
              HostName #{info[:host]}
              User #{info[:username]}
              Port #{info[:port]}
              UserKnownHostsFile /dev/null
              StrictHostKeyChecking no
              PasswordAuthentication no
            #{keys.join("\n")}
              IdentitiesOnly yes
              LogLevel FATAL
          CFG
          machine.ui.info("ssh-config written to #{SSH_CONFIG}  (use: ssh -F ssh-config proxmox)")
        end
      end
    end

    # Report the KVM state inside Proxmox (nested virtualization check).
    pve.vm.provision "shell", name: "check-kvm", run: "always", inline: <<~SH
      if [ -e /dev/kvm ]; then
        echo "Nested virtualization: /dev/kvm present - KVM VMs will run accelerated."
      else
        echo "Nested virtualization: /dev/kvm missing - VMs need 'KVM hardware virtualization = No' (slow)."
      fi
      ip -br addr show eth1 || true
    SH
  end
end
