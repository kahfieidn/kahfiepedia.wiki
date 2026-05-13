Langkah-langkah install SSH di Alpine container

## Update repository dan install OpenSSH

```
apk update
apk add openssh
```

## Buat folder runtime untuk sshd

```
mkdir -p /var/run/sshd
```

## Set password untuk root (opsional, supaya bisa login SSH)

```
echo "root:rootpassword" | chpasswd
```

## Izinkan login root melalui SSH

Edit /etc/ssh/sshd_config dengan vi atau nano (kalau sudah terinstall):

vi /etc/ssh/sshd_config

Ubah atau tambahkan:

PermitRootLogin yes
PasswordAuthentication yes

## Jalankan SSH server

```
ssh-keygen -A
ls /etc/ssh/ssh_host_*
/usr/sbin/sshd -p [PORT]
```


# Docker Tailscale Template

```
---
version: "3.7"
services:
  ts-authkey-test:
    image: tailscale/tailscale:latest
    container_name: ts-authkey-test
    hostname: authkey-test
    environment:
      - TS_AUTHKEY=[TS_KEY_AUTH]
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_USERSPACE=false
    volumes:
      - /home/jagoankode:/u_nas
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - net_admin
    restart: unless-stopped
  nginx-authkey-test:
    image: nginx
    network_mode: service:ts-authkey-test
```