<details>
<summary><b>Overview</b></summary>

This lab focused on deploying and configuring a complete Active Directory infrastructure on Windows Server 2025 within our Proxmox cluster. The goal was to set up a Domain Controller (DC) with integrated DNS, DHCP, and File Services, then join a client workstation to the domain and implement centralized management through Group Policy Objects (GPOs).

<img width="1617" height="732" alt="image" src="https://github.com/user-attachments/assets/8345924b-fabb-4b14-bc37-e156ee260a7a" />


</details>

<details>
<summary><b>Prerequisites and Storage Configuration</b></summary>

Before to Start, We need to delete our ZFS
<img width="1242" height="773" alt="image" src="https://github.com/user-attachments/assets/6962e380-63e9-4b66-9bb5-f2863795fb94" />
> I've already did it.
After taht I've created a directory 

<img width="848" height="700" alt="image" src="https://github.com/user-attachments/assets/23176d01-a33e-441c-80e7-670b14b2bdcd" />

So i've created the directory storage.
The directory was created in the first Hyp, it works for the Datacenter because we've a cluster.

After that I've installed the 2 ISO needed for the lab

<img width="1005" height="812" alt="image" src="https://github.com/user-attachments/assets/acf9e53a-ebf4-4ac3-adff-195d7cb7bfb0" />

</details>

<details>
<summary><b>Virtual Machine Creation</b></summary>

<img width="762" height="273" alt="image" src="https://github.com/user-attachments/assets/45efbda7-9351-4e50-af1b-97738ba76862" />

<img width="751" height="482" alt="image" src="https://github.com/user-attachments/assets/319fd9a1-26c0-4b3c-b47a-290460f34b0d" />


</details>

<details>
<summary><b>Windows Server Installation</b></summary>

So I started de vm to install de windows server
Choose the desktop version otherwise you only will have to deal with the powersHELL

> Important think to know, Windows has not the possibilities to detect de disk. So I choose to add a driver with this command 

<img width="712" height="552" alt="image" src="https://github.com/user-attachments/assets/a01cf03e-e3bc-41c6-b89f-04e4f604b28e" />

After that the disk is visible and we can select it.
 USER Administrator PWD Administrator1234!

</details>

<details>
<summary><b>Domain Controller Configuration</b></summary>

After the installation : 

1. Change the Name : 

I've renammed the computer ```DC-01```
<img width="227" height="86" alt="image" src="https://github.com/user-attachments/assets/761d926f-2fcb-496c-8579-e0122b6eaa8a" />


2. Set the ip address:

> I didn't find de menu so I've received a quick tips:
<img width="986" height="655" alt="image" src="https://github.com/user-attachments/assets/1c04940c-72e4-4363-aaf4-e108466e2274" />
10

</details>

<details>
<summary><b>DHCP Configuration</b></summary>

Contenu ici.

</details>

<details>
<summary><b>Active Directory Structure</b></summary>

Contenu ici.

</details>

<details>
<summary><b>Client Configuration and Domain Join</b></summary>

Contenu ici.

</details>

<details>
<summary><b>Group Policy Configuration</b></summary>

Contenu ici.

</details>

<details>
<summary><b>Final Configuration Summary</b></summary>

Contenu ici.

</details>

<details>
<summary><h2>Tips, Troubleshooting & FAQ</h2></summary>

Contenu ici.

</details>



