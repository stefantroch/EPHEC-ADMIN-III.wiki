## Introduction

In this fourth lab, you will learn more about the Active Directory service, and in particular the
concepts related to the FSMO. 

## Prerequisite

Before you start, I advise you to read the following articles to understand what an active
directory is and how the FSMO comes into play in this context:

VM created
<img width="1211" height="427" alt="image" src="https://github.com/user-attachments/assets/afa8d88c-23b7-4ee9-b37d-4d9492d78079" />

So I finally decided to convert de Windows client into our second AD server
So to do that : ```manage > Add Roles & Features > Select AD & DNS(like the first one)```
problem:
First problem, I forgot to log on with an Admin account. ( pwd : MotDePasse123!)

<img width="328" height="128" alt="image" src="https://github.com/user-attachments/assets/cb2d1318-c112-4904-9bf0-2f07282fb7ca" />
<img width="390" height="213" alt="image" src="https://github.com/user-attachments/assets/96f86938-5075-49fd-a390-3137cdb17201" />


before that I Obviously fixed the IP address.

<img width="788" height="557" alt="image" src="https://github.com/user-attachments/assets/f2e4c474-d070-4f31-b1ce-2ace975a47b6" />


<img width="737" height="467" alt="image" src="https://github.com/user-attachments/assets/6cc89d32-aaad-4bff-80de-f5d73fea1a96" />


Initial Setup & FSMO Roles

So Before testing everything we would like to ensure that everything is correctly  configured:

Pirmary DC : DC-01 on ```10.20.0.2```
Secondary DC : DC-01-Slave on ```10.20.0.20```

we run this command : 
```bash
netdom query fsmo
```
<img width="461" height="140" alt="image" src="https://github.com/user-attachments/assets/0368eb40-89d4-423a-8ea8-98484a66722a" />

