```markdown
Работа с NFS  

Устанавливаем сервер NFS:
apt install nfs-kernel-server

Проверяем
systemctl status nfs-kernel-server.service
● nfs-server.service - NFS server and services
     Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; preset: enabled)
     Active: active (exited) since Fri 2026-04-24 11:02:16 UTC; 37s ago
   Main PID: 1928 (code=exited, status=0/SUCCESS)
        CPU: 6ms

Проверяем
ss -tnplu | grep 2049
tcp   LISTEN 0      64                               0.0.0.0:2049       0.0.0.0:*                                             
tcp   LISTEN 0      64                                  [::]:2049          [::]:*                                             
root@srv:~# ss -tnplu | grep 111
udp   UNCONN 0      0                                0.0.0.0:111        0.0.0.0:*    users:(("rpcbind",pid=1416,fd=5),("systemd",pid=1,fd=100))
udp   UNCONN 0      0                                   [::]:111           [::]:*    users:(("rpcbind",pid=1416,fd=7),("systemd",pid=1,fd=102))
tcp   LISTEN 0      4096                             0.0.0.0:111        0.0.0.0:*    users:(("rpcbind",pid=1416,fd=4),("systemd",pid=1,fd=96))
tcp   LISTEN 0      4096                                [::]:111           [::]:*    users:(("rpcbind",pid=1416,fd=6),("systemd",pid=1,fd=101))


Создаём и настраиваем директорию
mkdir -p /srv/share/upload
chown -R nobody:nogroup /srv/share
chmod 0777 /srv/share/upload 

cat << EOF > /etc/exports /srv/share 192.168.1.159/32(rw,sync,root_squash) EOF

exportfs -r

exportfs -s
 192.168.1.159/32(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)


Настраиваем клиент NFS

sudo apt install nfs-common


Добавляем в /etc/fstab строку
echo "192.168.1.162:/srv/share/ /mnt nfs vers=3,noauto,x-systemd.automount 0 0" >> /etc/fstab

systemctl daemon-reload
systemctl restart remote-fs.target

mount | grep mnt
systemd-1 on /mnt type autofs (rw,relatime,fd=50,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=3725)
192.168.1.162:/srv/share/ on /mnt type nfs (rw,relatime,vers=3,rsize=1048576,wsize=1048576,namlen=255,hard,fatal_neterrors=none,proto=tcp,timeo=600,retrans=2,sec=sys,mountaddr=192.168.1.162,mountvers=3,mountport=42572,mountproto=udp,local_lock=none,addr=192.168.1.162)
nsfs on /run/snapd/ns/snapd-desktop-integration.mnt type nsfs (rw)


На сервере
Создаём тестовый файл в  /srv/share/upload/
touch check_file

root@srv:/srv/share/upload# ls
check_file



На клиенте
alex@pc:/mnt/upload$ ls
check_file
```
