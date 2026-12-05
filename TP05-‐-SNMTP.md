##Introduction

This fifth lab will allow you to put into practice concepts related to infrastructure monitoring.
As part of this lab, you will install a LibreNMS server and add hosts to monitor.

## Laboratory

### Prerequisite

To be able to perform this lab, you need a functional Proxmox infrastructure. You must
therefore have a cluster of two Proxmox hosts on which it is possible to deploy virtual
servers with internet connectivity.

<img width="310" height="365" alt="image" src="https://github.com/user-attachments/assets/aa885bc5-7a9f-4f1a-be84-1d892a96e214" />

So in green you can see our cluster.
in Red our 2 serveurs AD Windows.
In blue our 2 VM Linux (Desktop and LTE versions).


### Install LibreNMS
https://docs.librenms.org/Installation/Install-LibreNMS/#prepare-linux-server
i follow all of this tuto


<img width="1276" height="860" alt="image" src="https://github.com/user-attachments/assets/c97d300f-a409-4085-ba97-bff1f7780cde" />


( rajoute quelque passages clés de l'installation + le probleme qu'on rencontre depuis le jump server)

precise par étape chaque étape de l'installation librenms avec le but de code correspondant et les erreurs renconrees pour mariadb j'ai garde le pwd password ( pas secure mais cest un cadre éducatif ici)

<img width="737" height="550" alt="image" src="https://github.com/user-attachments/assets/451f1493-f14c-4582-bd5b-122663cccfe6" />

pwd classico $StBe2026$ met les ici je men fou 

api key : 
<img width="535" height="795" alt="image" src="https://github.com/user-attachments/assets/09abf684-f77e-43ab-8898-e35f0bfdaed6" />

```bash
benja@Labo1:/opt/librenms$ sudo cat .env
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

<img width="2510" height="1102" alt="image" src="https://github.com/user-attachments/assets/8baaaec4-6deb-4be1-9676-52de7b8a2a03" />


pour les erreurs rencotnrees : 

benja@Labo1:~$ sudo cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
benja@Labo1:~$ sudo chmod 644 /etc/cron.d/librenms


pb avc python cron 

```benja@Labo1:~$ ls -l /etc/cron.d/librenms
-rw-r--r-- 1 root root 874 Dec  4 12:05 /etc/cron.d/librenms
benja@Labo1:~$ cat /etc/cron.d/librenms
33   */6  * * *   librenms    /opt/librenms/cronic /opt/librenms/discovery-wrapper.py 1
*/5  *    * * *   librenms    /opt/librenms/lnms device:discover new >> /dev/null 2>&1

*/5  *    * * *   librenms    /opt/librenms/cronic /opt/librenms/poller-wrapper.py 16
*    *    * * *   librenms    /opt/librenms/alerts.php >> /dev/null 2>&1

*/5  *    * * *   librenms    /opt/librenms/poll-billing.php >> /dev/null 2>&1
01   *    * * *   librenms    /opt/librenms/billing-calculate.php >> /dev/null 2>&1
*/5  *    * * *   librenms    /opt/librenms/check-services.php >> /dev/null 2>&1

# Daily maintenance script. DO NOT DISABLE!
# If you want to modify updates:
#  Switch to monthly stable release: https://docs.librenms.org/General/Releases/
#  Disable updates: https://docs.librenms.org/General/Updating/
19   0    * * *   librenms    /opt/librenms/daily.sh >> /dev/null 2>&1
```
solution 
``` sudo cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
sudo chown root:root /etc/cron.d/librenms
sudo chmod 644 /etc/cron.d/librenms
sudo systemctl restart cron```


<img width="2493" height="485" alt="image" src="https://github.com/user-attachments/assets/208146f6-0dbc-4d64-81fb-6796bee39e80" />
 last warnign
```benja@Labo1:~$ ./daily.sh
-bash: ./daily.sh: No such file or directory
benja@Labo1:~$ cd /opt/
benja@Labo1:/opt$ cd librenms/
benja@Labo1:/opt/librenms$ ./daily.sh
ERROR: You must run this script as librenms
benja@Labo1:/opt/librenms$ sudo su - librenms
librenms@Labo1:~$ ./daily.sh
Clearing bootstrap caches                          OK
Updating to latest codebase                        OK
Updating Composer packages                         OK
Updated from c843d9ba5f to 03c0ce2718              OK
Updating SQL-Schema                                OK
Cleaning up DB                                     OK
librenms@Labo1:~$ exit
logout
benja@Labo1:/opt/librenms$

benja@Labo1:/opt/librenms$ lnms config:set base_url http://10.8.0.53


  Error: lnms must be run as the user librenms.


benja@Labo1:/opt/librenms$ sudo su - librenms
librenms@Labo1:~$ lnms config:set base_url http://10.8.0.53
librenms@Labo1:~$

```

ok tt mes warn resolu
<img width="1116" height="92" alt="image" src="https://github.com/user-attachments/assets/768a1e33-67a9-419a-ad6b-161502882b35" />
 heureusemenbt que ja iback up le fichier env.

<img width="2527" height="497" alt="image" src="https://github.com/user-attachments/assets/3d01ab1e-1f70-4f35-9f05-42c872ef43db" />

apt install snmpd
apt install -y snmpd
nano /etc/snmp/snmpd.conf

agentAddress udp:161
rocommunity labo5
sysLocation Labo EPHEC
sysContact benja


Echange entre snmtp et les 2 proxmox

<img width="1667" height="400" alt="image" src="https://github.com/user-attachments/assets/b2860923-170f-4953-8c03-e658681aed12" />

on peut y voir les differents OID


voici une trame : un GET REQUEST

<img width="322" height="130" alt="image" src="https://github.com/user-attachments/assets/97330f8c-ddfb-453e-ae07-bbb7e15330c9" />


avec un community en clair. pas ouf.


<img width="1307" height="132" alt="image" src="https://github.com/user-attachments/assets/377ad83f-7a84-423f-867a-55b10d407430" />


8 firsts tram We have all types of request 

<img width="647" height="421" alt="image" src="https://github.com/user-attachments/assets/9aed6473-feba-4d92-8f34-df280f985f6d" />


request 1/2


 6 reponse
<img width="527" height="416" alt="image" src="https://github.com/user-attachments/assets/ef0eb787-2282-40c4-99f3-6092fcc2466c" />

8 response
<img width="587" height="265" alt="image" src="https://github.com/user-attachments/assets/417c8502-e970-4635-a657-fee6ce2850ad" />
