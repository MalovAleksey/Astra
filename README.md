# Astra

**Настройка сети***
```bash
sudo tee /etc/network/interfaces > /dev/null << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 77.88.8.8
EOF
```
## Ansible

**Первоначальная настройка**

```bash
apt update
apt install -y ansible sshpass
```
```bash
mkdir -p /etc/ansible
ansible-config init --disabled > /etc/ansible/ansible.cfg
```
**/etc/ansible/ansible.cfg**
```bash
[defaults]
inventory = /etc/ansible/hosts
host_key_checking = False
interpreter_python = auto_silent
remote_user = admin

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True

```
**Установка semaphore**
```bash
wget https://github.com/semaphoreui/semaphore/releases/download/v2.20.23/semaphore_2.20.23_linux_amd64.deb
apt install ./semaphore_2.20.23_linux_amd64.deb
```

```bash
#Подготовка директорий и пользователя
useradd --system --create-home --home-dir /var/lib/semaphore --shell /usr/sbin/nologin semaphore
mkdir -p /etc/semaphore /var/lib/semaphore/playbooks
chown -R semaphore:semaphore /etc/semaphore /var/lib/semaphore
```
```bash
#Первоначальная настройка (semaphore setup)
sudo -u semaphore semaphore setup --config /etc/semaphore/config.json
```
```bash
#What database to use:
4

#db Hostname (default /tmp/database.sqlite):
/var/lib/semaphore/database.sqlite

#Playbook path (default /tmp/semaphore):
/var/lib/semaphore/playbooks

#Public URL (optional, example: https://example.com/semaphore): Чтобы открывался но IP:3000 оставьте пустым.
https://semaphore.itadmin.su

Enable email alerts? (yes/no) (default no):
Enable telegram alerts? (yes/no) (default no):
Enable slack alerts? (yes/no) (default no):
Enable Rocket.Chat alerts? (yes/no) (default no):
Enable Microsoft Team Channel alerts? (yes/no) (default no):
Enable LDAP authentication? (yes/no) (default no):
```
#Создание службы systemd для автозапуска

```bash
tee /etc/systemd/system/semaphore.service > /dev/null <<EOF
[Unit]
Description=Semaphore UI (Ansible Web UI)
Documentation=https://semaphoreui.com  
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=semaphore
Group=semaphore
ExecStart=/usr/bin/semaphore server --config /etc/semaphore/config.json
Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF
```
```bash
systemctl daemon-reload
systemctl enable --now semaphore
systemctl status semaphore
```
#Файл настроек
nano /etc/semaphore/config.json

```bash
#Смена пароля администратора при необходимости
sudo -u semaphore semaphore user add \
  --config /etc/semaphore/config.json \
  --admin \
  --login admin \
  --name "Administrator" \
  --email "admin@itadmin.su" \
  --password 'ВашНовыйПароль123!'

```

## Обновление Astra Linux Desktop с 1.7 до 1.8

Подготовка пакетов

```bash
apt install astra-full-upgrade fly-notifications fly-update-notifier-major -y
apt policy astra-full-upgrade
astra-full-upgrade self-upgrade
apt policy astra-full-upgrade
```

Редактируем файл, при необходимости меняем репозитории.

```bash
nano /usr/lib/python3/dist-packages/astra_upgrade/configs/upgrade.conf.yaml

```
или 
```bash
nano /etc/astra-upgrade/configs/upgrade.conf.yaml
```
```bash
nesting_upgrade: true
```
```bash
check_gpg: false
```
Выполняем проверку

```bash
astra-full-upgrade check
```

Запускаем обновление

```bash
astra-full-upgrade enable
```
или

```bash
astra-full-upgrade force
```


## Локальные репозитории

```bash
 rsync --delete -avLz --info=progress2 dl.astralinux.ru::astra/astra/stable/2.12_x86-64/repository/ /srv/repo/alce
```

```bash
echo "deb file:///srv/repo/alce stable main contrib non-free" >>  /etc/apt/sources.list
```

```bash
 apt install apt-mirror python3 parsec-tests ufw xfsprogs lsb-release
```

```bash
cat << 'EOF' > /etc/apt/mirror.list
set base_path    /srv/repo/alse17
set nthreads     10
set _tilde 0

deb https://dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-main/ 1.7_x86-64 main contrib non-free
deb https://dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-base/ 1.7_x86-64 main contrib non-free
deb https://dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-extended/ 1.7_x86-64 main contrib non-free
EOF
```

```bash
apt-mirror
ls -la /srv/repo/alse17/
du -h /srv/repo/alse17/
```

```bash
cat << 'EOF' > /etc/apt/sources.list
deb file:///srv/repo/alse17/mirror/dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-main 1.7_x86-64 main contrib non-free
deb file:///srv/repo/alse17/mirror/dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-base 1.7_x86-64 main contrib non-free
deb file:///srv/repo/alse17/mirror/dl.astralinux.ru/astra/frozen/1.7_x86-64/1.7.11/repository-extended 1.7_x86-64 main contrib non-free
EOF
```

## Диски

Если система не видит новый диск
```bash
echo 1 | sudo tee /sys/bus/pci/rescan
```


### LVM

Установка lvm2

```bash
sudo apt update && sudo apt install -y lvm2
```

Создание физического тома (Physical Volume):

```bash
sudo pvcreate /dev/sdb
```

Создание группы томов (VG)

```bash
sudo vgcreate vg_data /dev/sdb
```

Создание логического тома (LV)

```bash
sudo lvcreate -l 100%FREE -n lv_storage vg_data
```

или

```bash
sudo lvcreate -L 5G -n lv_storage vg_data
```

Создать файловую систему (например, ext4)

```bash
sudo mkfs.ext4 /dev/vg_data/lv_storage
```

UUID нового раздела

```bash
sudo blkid /dev/vg_data/lv_storage
```
или

```bash
lsblk -f /dev/vg_data/lv_storage
```

Добавьте строку в /etc/fstab

```bash
UUID=  /mnt/data  ext4  defaults  0  2
```
```bash
systemctl daemon-reload
mount -a
```


#### Расширить LVM за счет нового диска.

Создание физического тома (Physical Volume) на новом диске

```bash
sudo pvcreate /dev/sdc
```
Добавление диска в группу томов vg_data

```bash
sudo vgextend vg_data /dev/sdc
```

Расширение логического тома и файловой системы

```bash
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_storage
```

или если нужно расширить на часть диска

```bash
sudo lvextend -r -L +20G /dev/vg_data/lv_storage
```
                                                                                                                                                                          
Проверить свободный остаток
```bash
sudo vgs
```

### Мандатный доступ и целостность
```bash
pdp-id
```

```bash
pdpl-user -i 63 user1
```

```bash
usermod -aG astra-admin,sudo user1
```

Проверка общего статуса МКЦ
```bash
sudo astra-mic-control status
```
Проверка расширенного режима.
```bash
sudo astra-strictmode-control status
```
Включить\отключить
```bash
sudo astra-mic-control enable
```
```bash
sudo astra-mic-control disable
```
Проверка настроек пользователя
```bash
sudo pdpl-user root
```
Просмотр метки файла или папки.

```bash
pdp-ls -la /etc/hosts
```
Установка уровня целостности на файл.
```bash
sudo pdpl-file -i 63 /etc/hosts
```
Проверка уровней запущенных процессов.

```bash
pdpl-ps
```

### Обновление с диска

```
mount /путь/к/файлу.iso /media/cdrom
```

```bash
apt-cdrom -m add && apt update && apt dist-upgrade
```
```bash
gostsumm -d /dev/sr0
```

**Установить mkpasswd**
```bash
apt update && apt install -y whois
```
```bash
mkpasswd -m sha-512
```

**Сгенерировать пароль**
```bash
pwgen -s -y -1 16 1
```

**Создать пользователя**
```bash
useradd -m -s /bin/bash -G sudo,docker -p '$PASS_HASH' user_name
```

**Смена пароля пользователя**
```bash
usermod -p 'hash_passsword' user_name
```

**Зашифровать файл**
```bash
gpg -c --cipher-algo AES256 secret.txt
```
```bash
gpg -d secret.txt.gpg > secret.txt
```


