## Misal 2 IP dengan segmen berbeda di 1 NIC

### IP 1 (IP Utama / Proxmox)

```
IP Address : 102.20.30.40/23
Subnet Mask : 255.255.255.254
Gateway : 102.20.30.1
```

### IP 2 (IP VM)

```
IP Address : 202.20.30.40/23
Subnet Mask : 255.255.255.254
Gateway : 202.20.30.1
```

# Konfigurasi Interface (Server Proxmox)

```
nano /etc/network/interfaces
```

Ubah isi file dengan

```
auto lo
iface lo inet loopback

auto enp1s0
iface enp1s0 inet manual

auto vmbr0
iface vmbr0 inet static
    address 102.20.30.40/23
    gateway 102.20.30.1
    bridge-ports enp1s0
    bridge-stp off
    bridge-fd 0
```

save dan exit

```
reboot
```

# Konfigurasi IP Address (VM)

Pilih konfigurasi manual dan masukkan detail berikut

```
IP Address : 202.20.30.40
Subnet Mask : 255.255.255.254
Gateway : 102.20.30.1
DNS 1 : 8.8.8.8
DNS 2 : 1.1.1.1
```

Apabila perubahan IP dilakukan setelah VM Aktif, reboot server.

```
reboot
```