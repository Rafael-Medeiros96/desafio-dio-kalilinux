# desafio-dio-kalilinux

🔐 Laboratório prático de Cybersecurity utilizando Kali Linux e a ferramenta Medusa (com apoio do Hydra) contra ambientes vulneráveis (Metasploitable 2 e DVWA). O projeto simula e documenta ataques de força bruta em FTP, automação em formulário web (DVWA), enumeração SMB e Password Spraying, além de apresentar medidas de mitigação.

Este são os passos que realizei:

1 - Primeiramente na maquina virtual da Metasploitable 2 executei o comando para descobrir o IP do host:

<img width="734" height="204" alt="image" src="https://github.com/user-attachments/assets/7106f392-1beb-469a-a65a-719ef18646e5" />

Como pode ser visto na imagem acima, é o IP 192.168.56.101.

2 - Logo após no Kali Linux, criei as wordlists para cada tipo de ataque na pasta home:

<img width="705" height="164" alt="image" src="https://github.com/user-attachments/assets/b37be601-e6d7-48cd-99d5-38457b1e1239" />

3 - Primeiramente verifiquei as portas que estão abertas deste host utilizando nmap:

<img width="1023" height="581" alt="image" src="https://github.com/user-attachments/assets/ac4bbd5c-b4bd-4650-bede-76c77c05ea41" />

4 - Depois de analisar as portas, criei os wordlists para cada serviço onde o ataque seria realizado, organizando por pasta:

<img width="705" height="164" alt="image" src="https://github.com/user-attachments/assets/fef67617-586e-44b1-b4ea-96a47d1efe83" />

5 - Na primeira tentativa de ataque do FTP
