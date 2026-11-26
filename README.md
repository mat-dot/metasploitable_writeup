# metasploitable_writeup
Aqui mostro minha metodologia por trás do meu ataque a maquina Metasploitable 2 usando brute force, enumeracao de SMB e password spraying.

Realizei o ataque de um Kali Linux no VirtualBox conectado a mesma rede (internal only) do Metasploitable 2.

## Reconhecimento

Comecei rodando um nmap para descobrir as portas abertas e quais servicos estao rodando:                                                          
``` nmap -sV <ip_do_metasploitable> ```
