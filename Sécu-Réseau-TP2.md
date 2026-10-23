# Mission 1 — Cartographier et justifier ses observations (~55 min)


Base : Borck, week4 — Nmap Scanning & Scan Reporting, parties 1, 2, 3, 5 et 7. Nous utilisons les
mêmes types de cibles ; l'attaquant est votre Kali, pas le conteneur du guide. Les adresses de
notre énoncé priment.

* 1a — Qui répond ?

<img width="753" height="668" alt="image" src="https://github.com/user-attachments/assets/c88b393a-b4c4-40d8-bacc-89f8601c6979" />

* 1b — Quels ports, quels services ?

<img width="837" height="842" alt="image" src="https://github.com/user-attachments/assets/8a7e79c3-0f6d-4018-9bfb-b2450097ea40" />

<img width="942" height="413" alt="image" src="https://github.com/user-attachments/assets/a3800d57-bd71-4586-be03-3b7cf4f76a13" />








<img width="860" height="268" alt="image" src="https://github.com/user-attachments/assets/dde74edd-a2b8-4a04-aa5e-18248b819b6c" />


<img width="830" height="386" alt="image" src="https://github.com/user-attachments/assets/d2335a61-ec13-4348-8315-4fe5ef76a2a2" />


* 1c — Comparer deux façons de scanner


<img width="665" height="636" alt="image" src="https://github.com/user-attachments/assets/8a1ca5f6-dc2a-4095-8f72-17f9db508faf" />

| Question | SYN : `-sS` | TCP connect : `-sT` |
|---|---|---|
| Ports trouvés dans ton test | 22 ouvert, 80 fermé | 22 ouvert, 80 fermé |
| Privilèges nécessaires sur Kali | Oui, généralement avec `sudo`, pour fabriquer les paquets | Pas besoin de `sudo` : Nmap demande au système d’établir la connexion |
| Établissement sur un port ouvert | Connexion commencée, puis interrompue avant sa finalisation | Connexion TCP complètement établie, puis fermée |


* 1d — Un script pour une question précise


<img width="930" height="887" alt="image" src="https://github.com/user-attachments/assets/36eee288-4510-46bc-9461-639c14d77d00" />


# Mission 2 — Faire parler les services (~55 min)

* 2a- SMB: Questce qui change avec un compte?

<img width="1176" height="642" alt="image" src="https://github.com/user-attachments/assets/313fbf33-59b6-4c31-971e-d0c476224aa5" />

<img width="828" height="511" alt="image" src="https://github.com/user-attachments/assets/c6631acc-66ad-4a6b-a2e6-de3d25412109" />


2b — MySQL :inspection avec l'accès administrateur fourni


<img width="1227" height="687" alt="image" src="https://github.com/user-attachments/assets/42d7fe34-eea3-4b72-bec6-b84a143e7356" />

