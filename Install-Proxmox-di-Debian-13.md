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

```
reboot
```

Akses Proxmox : https://ip_address:8006/

# Buka port 8006 proxmox

```
iptables -A INPUT -p tcp --dport 8006 -j ACCEPT
```