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
<img width="891" height="402" alt="image" src="https://github.com/user-attachments/assets/e7e88c50-7497-454a-a4b8-3e462776e0a8" />
I had a fewp problem of replicas so now its ok.


1. Schema Master

Context The Schema Master is the gatekeeper of the Active Directory structure. Since there is only one Schema Master per forest, we wanted to verify that the schema becomes read-only when this specific controller is down.

Our Test

We simulated a failure by shuting down de DC-01

We logged into the secondary DC (DC-01-SLAVE) with the Administrator account.



We opened ADSI Edit and attempted to create a new attribute in the Schema partition.

<img width="417" height="232" alt="image" src="https://github.com/user-attachments/assets/7ff72898-45d7-46fd-ba38-2ffca81be3a4" />
<img width="567" height="382" alt="image" src="https://github.com/user-attachments/assets/2e234dbe-c8c3-4de8-b69f-e4e0bfbc44c5" />

<img width="698" height="303" alt="image" src="https://github.com/user-attachments/assets/b483ce4c-da59-47ee-801f-da5a887bf325" />



2. RID Master

3. PDC Emulator

