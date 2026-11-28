# metasploitable_writeup
Aqui mostro minha metodologia por trás do meu ataque a maquina Metasploitable 2 usando brute force, enumeracao de SMB e password spraying.

Realizei o ataque de um Kali Linux no VirtualBox conectado a mesma rede (internal only) do Metasploitable 2.

## Reconhecimento

Comecei rodando um nmap para descobrir as portas abertas e quais servicos estao rodando:                                                          
``` nmap -sV <ip_do_metasploitable> ```

Com isso foi possivel identificar diversas portas abertas:

<img width="1246" height="591" alt="image" src="https://github.com/user-attachments/assets/049dda61-e63d-43cf-977f-bf41f75a2adf" />
