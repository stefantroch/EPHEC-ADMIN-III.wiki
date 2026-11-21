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

I've a few problems for the internet. 
So I needed to setup de vlan on pfsence and also add some rules. I've added rules only for TCP protocols.
3. Define roles

<img width="720" height="488" alt="image" src="https://github.com/user-attachments/assets/f65359a0-5d3e-43ba-9b55-12d3c47eaa0e" />


</details>

<details>

<summary><h2>Promote your server as a Domain Controller</h2></summary>
<img width="677" height="313" alt="image" src="https://github.com/user-attachments/assets/3aa3ccc0-78d2-4c0b-89bc-eb397e490299" />

<img width="747" height="535" alt="image" src="https://github.com/user-attachments/assets/7c46de71-19f6-406d-97c8-2b9b1a9799c4" />


```bash
net user Administrator MotDePasse123!
```
<img width="546" height="233" alt="image" src="https://github.com/user-attachments/assets/c705eb23-e71a-46d9-9963-e4b8fada54d0" />

</details>


<details>
<summary><h2>DNS/h2></summary>

SO the configuration is on the network card of the machine so it's setp on on 127.0.0.1 so itself.
On the menu of the tools; DNS => forwardes 1.1.1.1
</details>
<details>
<summary><h2>DHCP/h2></summary>

```bash
# Authorize DHCP server in Active Directory
Add-DhcpServerInDC -DnsName "DC-LAB01.grp2_hyps1.lab" -IPAddress 10.2.0.2

# Create DHCP scope
Add-DhcpServerv4Scope `
  -Name "Lab-Clients" `
  -StartRange 10.20.0.100 `
  -EndRange 10.20.0.150 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Configure DHCP options (Gateway, DNS, Domain)
Set-DhcpServerv4OptionValue -ScopeId 10.20.0.0 `
  -Router 10.20.0.254 `
  -DnsServer 10.20.0.2 `
  -DnsDomain "grp2_hyps1.lab"

# Verify configuration
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 10.2.0.0

```
</details>



<details>
<summary><h2>Tips, Troubleshooting & FAQ</h2></summary>

Contenu ici.

</details>
```Active Directory Users and Computers ADUC```
USER OU
<img width="953" height="653" alt="image" src="https://github.com/user-attachments/assets/dc05b44f-5eb9-4bc1-99db-a186ef7999cd" />

<img width="897" height="690" alt="image" src="https://github.com/user-attachments/assets/583df311-1aff-4c0a-b7af-59dd4a3d54a5" />

User Stefan : PWD Test1234!
<img width="457" height="386" alt="image" src="https://github.com/user-attachments/assets/664bcee1-eedb-4891-ad6c-b8df23abbbf5" />


GROUP OU
<img width="442" height="375" alt="image" src="https://github.com/user-attachments/assets/4d5c0dc2-8480-4361-a5d3-2c570b600671" />

Computer OU

<img width="535" height="406" alt="image" src="https://github.com/user-attachments/assets/b436a7c0-3ef3-49bb-ad47-b9374d90d591" />

ADD USer in groups Students
<img width="386" height="152" alt="image" src="https://github.com/user-attachments/assets/30279552-c0f4-44dc-952e-0aba3e22bb97" />


Creation client

pb de storage
<img width="1592" height="815" alt="image" src="https://github.com/user-attachments/assets/eaf70de6-0745-43a4-873f-a7158bdbdf36" />

J'ai du creer un nouveau storage, et migrer storage car ya eu une erreur de creation de storage. et en fait en faisant le transfert jme suis rendu compte que creer un dsik storage le doublait

name du client : DC-01 Slave
<img width="813" height="560" alt="image" src="https://github.com/user-attachments/assets/304de43d-719a-4721-a044-27e02797daa3" />

ip 10.20.0.3 (dns) le master cest 10.20.0.2
le rajouter dans le domain
<img width="1020" height="450" alt="image" src="https://github.com/user-attachments/assets/c919fadc-31b4-414c-8ecb-10eb5af792ac" />

jai eu une erreur jai du set time zone correctly sur le slave

puis jai remis full dhcp dessus
<img width="1026" height="777" alt="image" src="https://github.com/user-attachments/assets/b64538a3-f1b2-4304-9aa9-09729f1df236" />

Erratum j'ai juste rentré Administrator en username et cetait bon
<img width="288" height="156" alt="image" src="https://github.com/user-attachments/assets/69aefaed-b809-4f27-b45f-2983c71386c7" />

<img width="660" height="426" alt="image" src="https://github.com/user-attachments/assets/6c389a82-d8e2-4338-8a87-88dadecba867" />

jai déplacé stefan dans user du coup et student aussi
 Je co avec stefan
<img width="698" height="542" alt="image" src="https://github.com/user-attachments/assets/c20fb08f-f8ec-44af-a540-b4cb7683b076" />

new PWD MotDePasse123!
je sais les pratiques sont pas bones de mattre ca ici en clair mais cest un exo et vu le nombre de labs qu'on a pas le choxi

ca ma saoule ca vouilait pas du coup depuis lad j'ai laissé TEST1234! et jai decoché le must change pwd

GPO's

NTP:
<img width="486" height="467" alt="image" src="https://github.com/user-attachments/assets/0f3513ad-f6be-4be2-aabd-2c44e8bb9625" />

<img width="955" height="478" alt="image" src="https://github.com/user-attachments/assets/9dbd36c0-5c16-4123-9a30-559c0fb566ee" />
 fai moi les schemas comme ca 

Group Policy Management
 └─ Forest: stu08.lab
     └─ Domains
         └─ stu08.lab              ← clic droit ICI pour NTP-Clients
             ├─ Default Domain Policy   ← clic droit → Edit pour les mots de passe
             ├─ Computers          ← ton OU : clic droit ICI pour RDP-Students
             ├─ Domain Controllers
             ├─ Groups
             ├─ users
             └─ Group Policy Objects

PWD

<img width="1085" height="638" alt="image" src="https://github.com/user-attachments/assets/e852a65d-c044-46a4-ab88-bfe3dc8c1175" />

j'ai rajotué un carac ici on a modifié lexistant


RDP

<img width="613" height="451" alt="image" src="https://github.com/user-attachments/assets/8221035e-10f8-4d19-9250-43b63afd978e" />
met les étapes avant et le schéma cmme pré&cement pour chaque etpa

<img width="405" height="480" alt="image" src="https://github.com/user-attachments/assets/5b27e4d4-07c8-44f0-b8b1-b69d53f59f35" />


```gpuupdate /force```


TEST

<img width="647" height="618" alt="image" src="https://github.com/user-attachments/assets/dda22d18-823b-43d5-8cdd-ba0cedbe8a41" />

<img width="1245" height="753" alt="image" src="https://github.com/user-attachments/assets/99426341-bf4b-44b6-b58a-892766e1d297" />

pour les autrees test je vais laisser comme ca cest good


Questions
1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.
2. What is a GPO? What is it for?
3. In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean?

repond au question ci dessus
Tout doit etreen anflais pas trop verbeux stp et une belle mise en page

merci
