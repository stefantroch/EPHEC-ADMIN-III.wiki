**Student:** Stéfan Troch & Benjamin Junion
**Group:** 08

# Lab 5 – SNMP

## Introduction

This lab puts infrastructure monitoring into practice: we install a **LibreNMS** server and add our two Proxmox hypervisors as monitored hosts using **SNMP**.

---

## 1. Infrastructure

<img width="310" height="365" alt="image" src="https://github.com/user-attachments/assets/aa885bc5-7a9f-4f1a-be84-1d892a96e214" />

- 🟩 Green: our Proxmox cluster (`hyps0801`, `hyps0802`)
- 🟥 Red: our 2 Windows AD servers
- 🟦 Blue: our 2 Linux VMs (Desktop and LTS versions)

<details>
<summary><b>Addressing plan</b></summary>

| Machine | Role | IP address |
|---|---|---|
| `hyps0801` | Proxmox hypervisor #1 | `172.31.80.8/24` (vmbr0) |
| `hyps0802` | Proxmox hypervisor #2 | `172.31.80.108/24` (vmbr0) |
| `Labo1` (VM 100) | LibreNMS server | `10.8.0.53/24`, gateway `10.8.0.254` |
| pfSense – LAN (vtnet1, `stuMgm`) | Management network | `172.31.80.208/24` |
| pfSense – OPT2 (VLAN 80 on vtnet2) | LibreNMS VM network | `10.8.0.254/24` |
| pfSense – WAN (vtnet0, `stuWan`) | Internet access | `172.31.90.8/24` |

```
 LibreNMS (10.8.0.53)
        │  VLAN 80
   [ pfSense ]──WAN 172.31.90.8 ──► Internet
        │  LAN 172.31.80.208
        ├── hyps0801 (172.31.80.8)
        └── hyps0802 (172.31.80.108)
```

</details>

<details>
<summary><b>Access</b></summary>

- The LibreNMS VM is **not reachable from the jump server** (different network, no route) → we reach it from home through our **VPN tunnel**.
- SSH on the VM listens on port **1307**:
  ```bash
  ssh -p 1307 benja@10.8.0.53
  scp -P 1307 benja@10.8.0.53:~/file .     # capital -P for scp!
  ```

</details>

<details>
<summary><b>Credentials (educational lab only – not secure)</b></summary>

| Account | Password |
|---|---|
| LibreNMS web admin | `sameUsual` |
| MariaDB user `librenms` | `password` |
| SNMP community (v2c) | `labo5` |

</details>

---

## 2. LibreNMS installation

Official guide followed: https://docs.librenms.org/Installation/Install-LibreNMS/

<img width="1276" height="860" alt="image" src="https://github.com/user-attachments/assets/c97d300f-a409-4085-ba97-bff1f7780cde" />

> ⚠️ Our VM runs **PHP 8.4**. Replace the PHP version used in the documentation by `8.4` in **every** path and service name (`/etc/php/8.4/...`, `php8.4-fpm`). Check yours with `php -v`.

<details>
<summary><b>2.1 Install the packages</b></summary>

**Goal:** install the web server, PHP, the database, and the SNMP tools.

```bash
sudo apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server \
  mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql \
  php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools \
  python3-systemd python3-pip rrdtool snmp snmpd unzip whois
```

</details>

<details>
<summary><b>2.2 Create the `librenms` user and download LibreNMS</b></summary>

**Goal:** LibreNMS runs under its own system user.

```bash
sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

</details>

<details>
<summary><b>2.3 Set permissions</b></summary>

```bash
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

</details>

<details>
<summary><b>2.4 Install PHP dependencies</b></summary>

**Goal:** download the PHP libraries LibreNMS needs (Composer).

```bash
sudo su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

> ❗ **Error met:** `su - librenms` asks for a password we don't have.
> **Why:** `librenms` is a system account with **no password**.
> **Fix:** use `sudo su - librenms` (sudo asks for *your own* password).

</details>

<details>
<summary><b>2.5 Set the timezone</b></summary>

**Goal:** PHP and the system must use the same timezone.

Edit **both** files:
```bash
sudo nano /etc/php/8.4/fpm/php.ini
sudo nano /etc/php/8.4/cli/php.ini
```
Search with `Ctrl+W` → `date.timezone`, remove the `;` and set:
```ini
date.timezone = Europe/Brussels
```
Then:
```bash
sudo timedatectl set-timezone Europe/Brussels
```

> ❗ **Error met:** the documentation path `/etc/php/8.5/...` opened an empty file → our version is **8.4**.

</details>

<details>
<summary><b>2.6 Configure MariaDB</b></summary>

**Goal:** create the database and its user.

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
In the `[mysqld]` section add:
```ini
innodb_file_per_table=1
lower_case_table_names=0
```
```bash
sudo systemctl enable mariadb
sudo systemctl restart mariadb
sudo mysql -u root
```
```sql
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit
```

<img width="737" height="550" alt="image" src="https://github.com/user-attachments/assets/451f1493-f14c-4582-bd5b-122663cccfe6" />

> ❗ **Error met:** `mysql -u root` → `ERROR 1698 (28000): Access denied`.
> **Why:** MariaDB's root uses `unix_socket` authentication: only the Linux root user may log in.
> **Fix:** `sudo mysql -u root`.
>
> 💡 Run `systemctl` commands with `sudo`, otherwise you get repeated `AUTHENTICATING FOR org.freedesktop.systemd1...` prompts.

</details>

<details>
<summary><b>2.7 Configure PHP-FPM</b></summary>

**Goal:** a dedicated PHP pool running as `librenms`.

```bash
sudo cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
sudo nano /etc/php/8.4/fpm/pool.d/librenms.conf
```
Change:
```ini
[librenms]
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

</details>

<details>
<summary><b>2.8 Configure Nginx</b></summary>

**Goal:** serve the web interface.

```bash
sudo nano /etc/nginx/conf.d/librenms.conf
```
```nginx
server {
 listen      80;
 server_name 10.8.0.53;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
```
```bash
sudo rm /etc/nginx/sites-enabled/default /etc/nginx/sites-available/default
sudo nginx -t
sudo systemctl restart nginx php8.4-fpm
```

> 💡 `server_name` = the IP of the VM (no domain name in our lab).

</details>

<details>
<summary><b>2.9 `lnms` shortcut and SNMP on the VM itself</b></summary>

```bash
sudo ln -s /opt/librenms/lnms /usr/bin/lnms
sudo cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/

sudo cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
sudo nano /etc/snmp/snmpd.conf      # replace RANDOMSTRINGGOESHERE by labo5
sudo curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
sudo chmod +x /usr/bin/distro
sudo systemctl enable snmpd
sudo systemctl restart snmpd
```

</details>

<details>
<summary><b>2.10 Cron, scheduler and logrotate</b></summary>

**Goal:** LibreNMS polls the devices every 5 minutes and runs daily maintenance.

```bash
sudo cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
sudo chown root:root /etc/cron.d/librenms
sudo chmod 644 /etc/cron.d/librenms
sudo systemctl restart cron

sudo cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
sudo systemctl enable --now librenms-scheduler.timer

sudo cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```

</details>

<details>
<summary><b>2.11 Web installer</b></summary>

Open `http://10.8.0.53` → database (`librenms` / `password`) → create admin user.

API key:

<img width="535" height="795" alt="image" src="https://github.com/user-attachments/assets/09abf684-f77e-43ab-8898-e35f0bfdaed6" />

Resulting `/opt/librenms/.env` (back it up!):
```ini
APP_KEY=base64:BQU/hebA7Yv98IN7GLRCePJpnd04OfkrBTdTxuUwgyc=

DB_HOST=localhost
DB_DATABASE=librenms
DB_USERNAME=librenms
DB_PASSWORD=password

#APP_URL=

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US
APP_MAINTENANCE_DRIVER=file
APP_MAINTENANCE_STORE=database
PHP_CLI_SERVER_WORKERS=4

BCRYPT_ROUNDS=12

LOG_STACK=single

SESSION_ENCRYPT=false
SESSION_PATH=/
SESSION_DOMAIN=null
NODE_ID=6b12901fa6524
VAPID_PUBLIC_KEY=BG5miKM9noBz_jjfCajukY6YA-huFsTiJHSWOrSSOJKSLfXguLM20lwAwytkMFOh2bVpyJee5yge2LPzuBpGAz4
VAPID_PRIVATE_KEY=PgvzE78IhnIZYQNrVud67k66HW4UoZBjsgzJsWcMVrw
```

</details>

---

## 3. Validation errors and fixes

Check with **Settings → Validate Config** or:
```bash
sudo su - librenms
./validate.php
```

<img width="2510" height="1102" alt="image" src="https://github.com/user-attachments/assets/8baaaec4-6deb-4be1-9676-52de7b8a2a03" />

| Error | Fix |
|---|---|
| `Python wrapper cron entry is not present` | Re-copy the cron file with owner `root` and mode `644`, restart cron (§2.10). The file must contain the `poller-wrapper.py` line. |
| `Scheduler is not running` | Enable the timer (§2.10), wait 1–2 minutes, re-validate. |
| `Install is over 24 hours out of date` | Run `./daily.sh` **as librenms from `/opt/librenms`** (see below). |
| `APP_URL is not set correctly` | `lnms config:set base_url http://10.8.0.53` (as librenms). |

<img width="2493" height="485" alt="image" src="https://github.com/user-attachments/assets/208146f6-0dbc-4d64-81fb-6796bee39e80" />

```bash
benja@Labo1:/opt/librenms$ ./daily.sh
ERROR: You must run this script as librenms
benja@Labo1:/opt/librenms$ sudo su - librenms
librenms@Labo1:~$ ./daily.sh
Updating to latest codebase                        OK
Updating SQL-Schema                                OK
...
librenms@Labo1:~$ lnms config:set base_url http://10.8.0.53
```

> ❗ `lnms` and `daily.sh` **must** be run as the `librenms` user.

All warnings resolved:

<img width="1116" height="92" alt="image" src="https://github.com/user-attachments/assets/768a1e33-67a9-419a-ad6b-161502882b35" />

---

## 4. Network: reaching the hypervisors

<details>
<summary><b>Problem</b></summary>

Adding `172.31.80.8` failed: `Could not connect to 172.31.80.8 using ICMP`.

- The VM (`10.8.0.53`) sends its packets to pfSense, which forwards them to the hypervisor on the LAN (`172.31.80.0/24`).
- The hypervisor does not know `10.8.0.0/24` → it replies through **its own** default gateway (`172.31.80.254`, the school router) instead of pfSense → the reply is lost (**asymmetric routing**).
- The pfSense rules were not the problem (OPT2 already has an *Allow any* rule).

</details>

<details>
<summary><b>Solution: outbound NAT on the pfSense LAN</b></summary>

**Firewall → NAT → Outbound**
1. Mode: **Hybrid Outbound NAT** → Save
2. **Add** a mapping:

| Field | Value |
|---|---|
| Interface | LAN |
| Protocol | any |
| Source | `10.8.0.0/24` |
| Destination | `172.31.80.0/24` |
| Translation | **LAN address** |

3. Save → **Apply Changes**

Now the hypervisors see the requests coming from `172.31.80.208` (pfSense) and reply to it.

</details>

---

## 5. SNMP on the Proxmox hosts

<details>
<summary><b>Configure snmpd and add the devices</b></summary>

On **each** hypervisor:
```bash
apt install -y snmpd
nano /etc/snmp/snmpd.conf
```
```
agentAddress udp:161
rocommunity labo5
sysLocation Labo EPHEC
sysContact benja
```
```bash
systemctl restart snmpd
systemctl enable snmpd
```

Test from the LibreNMS VM:
```bash
snmpwalk -v2c -c labo5 172.31.80.8 1.3.6.1.2.1.1
```

> 💡 Without the MIB files installed, use the **numeric OID** (`system` gives `Unknown Object Identifier`).

Then in LibreNMS: **Devices → Add Device** → IP, SNMP **v2c**, community `labo5`.

> ❗ The first attempt used the default credential (`public`) → `No reply`. Set the community to `labo5`.

<img width="2527" height="497" alt="image" src="https://github.com/user-attachments/assets/3d01ab1e-1f70-4f35-9f05-42c872ef43db" />

</details>

---

## 6. Wireshark analysis

<details>
<summary><b>Capture</b></summary>

On the LibreNMS VM, during ~10 minutes (2 polling cycles):
```bash
sudo tcpdump -i ens18 udp port 161 or udp port 162 -w ~/snmp_v2c.pcap
sudo chown benja:benja ~/snmp_v2c.pcap
```
Retrieved from home (VPN):
```powershell
scp -P 1307 benja@10.8.0.53:~/snmp_v2c.pcap $HOME\Desktop\
```

</details>

<details>
<summary><b>Exchanges between LibreNMS and the 2 Proxmox</b></summary>

<img width="1667" height="400" alt="image" src="https://github.com/user-attachments/assets/b2860923-170f-4953-8c03-e658681aed12" />

We can see the different OIDs.

</details>

<details>
<summary><b>A GET REQUEST</b></summary>

<img width="322" height="130" alt="image" src="https://github.com/user-attachments/assets/97330f8c-ddfb-453e-ae07-bbb7e15330c9" />

The community is sent **in clear text**. Not great.

<img width="1307" height="132" alt="image" src="https://github.com/user-attachments/assets/377ad83f-7a84-423f-867a-55b10d407430" />

</details>

<details>
<summary><b>First 8 frames – all request types</b></summary>

<img width="647" height="421" alt="image" src="https://github.com/user-attachments/assets/9aed6473-feba-4d92-8f34-df280f985f6d" />

Request 1/2

Response 6:

<img width="527" height="416" alt="image" src="https://github.com/user-attachments/assets/ef0eb787-2282-40c4-99f3-6092fcc2466c" />

Response 8:

<img width="587" height="265" alt="image" src="https://github.com/user-attachments/assets/417c8502-e970-4635-a657-fee6ce2850ad" />

</details>

---

## 7. SNMP Theoretical Synthesis

<details>
<summary><b>1. OID and MIB</b></summary>

The **MIB** (Management Information Base) is a database that defines the structure of network equipment information. It contains variable definitions, types, and descriptions.

An **OID** (Object IDentifier) is the unique address of a variable in the MIB. It is a sequence of numbers separated by dots:

- `1.3.6.1.2.1.1.1.0` → `sysDescr` (system description)
- `1.3.6.1.2.1.1.3.0` → `sysUpTime` (uptime)

The monitoring server (LibreNMS) stores MIBs to translate OIDs into readable names.

</details>

<details>
<summary><b>2. Community and Authentication</b></summary>

In SNMPv1/v2c, there is no real authentication. The only mechanism is the **community string**: a shared string between manager and agent, transmitted **in clear text** with each request.

</details>

<details>
<summary><b>3. SNMPv3 Benefits</b></summary>

| Improvement | Description |
|---|---|
| Authentication | Users with password (hash) |
| Integrity | Signed requests against MITM attacks |
| Encryption | Data unreadable if intercepted |

</details>

<details>
<summary><b>4. SNMP Traps</b></summary>

An **SNMP Trap** is an asynchronous notification sent by the agent to the manager when an event occurs (interface down, critical error, etc.). Unlike polling, the agent initiates the communication for instant alerting.

</details>

---

## Bibliography

- LibreNMS – *Installing LibreNMS*. https://docs.librenms.org/Installation/Install-LibreNMS/
- Net-SNMP – *snmpd.conf manual page*. http://www.net-snmp.org/docs/man/snmpd.conf.html
- Netgate – *pfSense Outbound NAT*. https://docs.netgate.com/pfsense/en/latest/nat/outbound.html
- Wireshark Wiki – *SNMP*. https://wiki.wireshark.org/SNMP

## AI usage notice

Claude (Anthropic) was used as an assistant during this lab for:
- troubleshooting the installation and the network ;
- formatting this wiki page (structure, collapsible sections).

All commands were executed, tested and verified by us on our infrastructure.
