# desafio-dio-kalilinux

🔐 Laboratório prático de Cybersecurity utilizando Kali Linux e a ferramenta Medusa (com apoio do Hydra) contra ambientes vulneráveis (Metasploitable 2 e DVWA). O projeto simula e documenta ataques de força bruta em FTP, automação em formulário web (DVWA), enumeração SMB e Password Spraying, além de apresentar medidas de mitigação.

Este são os passos que realizei:

1 - Primeiramente na maquina virtual da Metasploitable 2 executei o comando para descobrir o IP do host:

<img width="734" height="204" alt="image" src="https://github.com/user-attachments/assets/7106f392-1beb-469a-a65a-719ef18646e5" />


2 - Primeiramente verifiquei as portas que estão abertas deste host utilizando nmap:

<img width="1023" height="581" alt="image" src="https://github.com/user-attachments/assets/ac4bbd5c-b4bd-4650-bede-76c77c05ea41" />


3 - Logo após no Kali Linux, criei as wordlists para cada tipo de ataque na pasta home:

<img width="705" height="164" alt="image" src="https://github.com/user-attachments/assets/b37be601-e6d7-48cd-99d5-38457b1e1239" />


4 - Na primeira tentativa de ataque do FTP , acessei a pasta com o wordlist do FTP e executei o comando utilizando o medusa, para descobrir o usuário e senha do FTP:

<img width="1368" height="856" alt="image" src="https://github.com/user-attachments/assets/602dd87d-559a-485e-b8e4-d724c754e1bd" />


5 - Logo após descobrir as credenciais do FTP, utilizei o hydra para verificar as credenciais do servidor web na porta 80 do host, do portal de acesso do dvwa:

<img width="1676" height="317" alt="image" src="https://github.com/user-attachments/assets/e72c6e2d-1cff-457a-9279-e7801be7efbb" />

<img width="1919" height="918" alt="image" src="https://github.com/user-attachments/assets/8d7fce99-44ba-4872-a78a-3353a9c74259" />

<img width="1919" height="924" alt="image" src="https://github.com/user-attachments/assets/31266882-93a9-41ea-8d33-431c48f7da8e" />

6 - No ultimo ataque, para descobrir a credencial de acesso do usuário SMB, foi utilizado as ferramentas enum4linux-ng e o clássico medusa, utilizando a técnica de Password Spraying:

<img width="561" height="856" alt="image" src="https://github.com/user-attachments/assets/9c9de5c3-f9a8-4bb0-a3da-d151bb2fd58a" />

<img width="1327" height="688" alt="image" src="https://github.com/user-attachments/assets/b2b36d91-65a2-4c6a-9136-01010dff1bde" />

<img width="1384" height="107" alt="image" src="https://github.com/user-attachments/assets/d8a121dd-fdfd-4604-b4ce-489902228ee7" />

<img width="474" height="814" alt="image" src="https://github.com/user-attachments/assets/f74aeed6-e186-4fc1-b72b-220976930d22" />
