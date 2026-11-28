---
title: "Shell et payloads"
date: 2026-03-06T10:00:00+02:00
draft: false
tags: ["pentest", "CPTS"]
categories: ["Pentest"]
summary: "Les fonctions d'exécution système en PHP , telles que shellexec(), exec(), system()et passthru(), peuvent être utilisées abusivement pour obtenir l'exécution…"
showToc: true
tocOpen: true
---

```shell-session
python -c 'import pty; pty.spawn("/bin/sh")' 
```

# Génération de Shell interactifs
## Qu'est-ce qu'un Web Shell ?
https://attack.mitre.org/techniques/T1505/003/
Les fonctions d'exécution système en PHP , telles que shell_exec(), exec(), system()et passthru(), peuvent être utilisées abusivement pour obtenir l'exécution de commandes.

https://blog.ropnop.com/upgrading-simple-shells-to-fully-interactive-ttys

### Connexion à la cible

```
xfreerdp /v:<ip> /u:htb-student
/p:HTB_@cademy_stdnt!
```

```
evil-winrm -i <ip> -u user -p password
```

```
ssh user@<ip> 
```

```
smbclient -U user \\\\<ip>\\SHARENAME
```

```
python3 smbserver.py -smb2support
CompData /home/<nameofuser>/Documents/
```

Utilise cewl pour générer une
liste de mots à partir des mots-clés
présents sur un site web.

```
cewl https://www.inlanefreight.com -d 4 -m 6 --
lowercase -w inlane.wordlist
```

```
for i in {1..254}; do (ping -c 1 172.16.119.${i} | grep "bytes from" &); done

```

```
proxychains4 nmap -sT -Pn -p 53,88,135,139,389,445,464,593,636,3268,3269,3389,5985 172.16.119.11
```