# Ubah Hostname

```
nano /etc/hostname
```

```
nano /etc/hosts
```

# Jika Baremetal menggunakan cloud-init

copy isi /etc/network/interfaces.d/50-cloud-init ke /etc/network/interfaces

```
nano /etc/network/interfaces.d/50-cloud-init
```

```
nano /etc/network/interfaces
```

```
nano /etc/cloud/cloud.cfg.d/99-custom-networking.cfg
```

Tambahkan

```
network: {config: disabled}
```

save dan exit

```
rm -f /etc/network/interfaces.d/50-cloud-init
```

```
reboot
```

# Tambah repository proxmox

```
nano /etc/apt/sources.list
```

Tambahkan

```
deb http://download.proxmox.com/debian/pve trixie pve-no-subscription
```

save dan exit, lalu jalankan.

```
wget https://enterprise.proxmox.com/debian/proxmox-release-trixie.gpg -O /etc/apt/trusted.gpg.d/proxmox-release-trixie.gpg
```

```
apt update
```

# Install Proxmox

```
apt install -y ifupdown2
```

```
apt install -y proxmox-ve open-iscsi
```

# Setting Network
```
nano /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto enp1s0
iface enp1s0 inet static
    address 207.148.119.248/23
    gateway 207.148.118.1
    post-up echo 1 > /proc/sys/net/ipv4/conf/all/proxy_arp
    post-up echo 1 > /proc/sys/net/ipv4/conf/enp1s0/proxy_arp
    post-up echo 1 > /proc/sys/net/ipv4/ip_forward

auto vmbr0
iface vmbr0 inet static
    address 207.148.119.248/23
    bridge-ports none
    bridge-stp off
    bridge-fd 0

    post-up echo 1 > /proc/sys/net/ipv4/conf/vmbr0/proxy_arp
    up ip route add 45.32.108.62/32 dev vmbr0
```

```
reboot
```

# Hapus Kernel Debian 13
```
uname -r
```

```
dpkg --list | grep linux-image
```

```
apt remove linux-image-amd64 'linux-image-6.12*'
```

```
apt autoremove --purge -y
```

```
update-grub
```

```
reboot
```

Akses Proxmox : https://ip_address:8006/

# Buka port 8006 proxmox

```
iptables -A INPUT -p tcp --dport 8006 -j ACCEPT
```

# Firewall
```
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
```