# metasploitable_writeup
Aqui mostro minha metodologia por trás do meu ataque a maquina Metasploitable 2 usando brute force, enumeracao de SMB e password spraying.

Realizei o ataque de um Kali Linux no VirtualBox conectado a mesma rede (internal only) do Metasploitable 2.

## Reconhecimento

Comecei rodando um nmap para descobrir as portas abertas e quais servicos estao rodando:                                                          
``` nmap -sV <ip_do_metasploitable> ```

Com isso foi possivel identificar diversas portas abertas:

<img width="1246" height="591" alt="image" src="https://github.com/user-attachments/assets/049dda61-e63d-43cf-977f-bf41f75a2adf" />

## Acesso inicial

### FTP

O servico que vamos explorar é o ftp rodando na porta 21

usando o medusa, foi possivel fazer um ataque de brute force e descobrir o usuario msfadmin e senha msfadmin no ftp

<img width="1244" height="265" alt="image" src="https://github.com/user-attachments/assets/8c747571-1ee8-453d-8eea-5885f122b0ee" />

<img width="313" height="179" alt="image" src="https://github.com/user-attachments/assets/fb4a09da-0455-410a-bcc8-a8ec64302cf0" />

### SMB

Agora nós vamos fazer a exploracao do SMB.
Usando o comando:                                    
``` smbclient -L 192.168.50.10 ```
e logando como anonymous é possivel ver que da pra ver as shares mesmo sem usuario e senha:

<img width="772" height="326" alt="image" src="https://github.com/user-attachments/assets/e87c40fc-8197-428c-9b7b-3e9f28a6adb6" />

Visando fazer uma enumeracao rápida e automatizada do SMB, irei utilizar a ferramenta enum4linux:                
```enum4linux -a 192.168.50.10 ```

É possivel observar que ele enumerou todos os usuarios do metasploitable:

<img width="287" height="579" alt="image" src="https://github.com/user-attachments/assets/17b9817b-8029-4f0f-ae78-5f0233083d61" />

utlizando essa lista como base fiz um ataque de password spraying contra alguns deles:

<img width="1280" height="504" alt="image" src="https://github.com/user-attachments/assets/37c69240-c5c3-4668-afe3-0003863e75b0" />


### Nmap

Apenas utilizando o nmap é possivel verificar várias vulnerabilidades para explorar:          
`nmap -sV -sC 192.168.50.10`                                                                              
com a flag -sC, o nmap agora utiliza uma serie de scripts.

Com isso descobri que o ftp aceita acesso anônimo:

<img width="488" height="223" alt="image" src="https://github.com/user-attachments/assets/c005f09a-5e4c-409c-bec1-bded74b2882e" />

adicionando a flag --script=default,vuln ao comando anterior, pude ter acesso a muito mais vulnerabilidades e CVEs, uma delas foi o CVE-2011-2523. Utilizando o searchsploit pude encontrar um exploit para esse CVE no qual vou utilizar para ganhar acesso a maquina.

<img width="608" height="212" alt="image" src="https://github.com/user-attachments/assets/6d650437-b64e-483b-a3be-7f9e80fc8ae7" />

<img width="1757" height="185" alt="image" src="https://github.com/user-attachments/assets/7d3f85c9-b2f2-4e60-9971-96644321d50b" />



No metasploit é possivel encontrar o mesmo exploit:

<img width="963" height="137" alt="image" src="https://github.com/user-attachments/assets/6a4dbccc-7d02-46c8-a28a-ea1b56375c57" />

Coloquei o RHOSTS (alvo) como 192.168.50.10 (ip do metasploitable 2) e LHOST como o ip da minha propria maquina, após isso executei o exploit:

<img width="927" height="122" alt="image" src="https://github.com/user-attachments/assets/d5413c71-f596-422b-a742-fb517727b005" />

Ganhei acesso a vm como root:

<img width="247" height="132" alt="image" src="https://github.com/user-attachments/assets/9e807171-09f7-4b1f-864e-69fb45b1a834" />
