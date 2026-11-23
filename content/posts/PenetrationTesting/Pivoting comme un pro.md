# Qu'est-ce que le pivotement ?

Le pivotement est une technique qui consiste à utiliser une machine compromise au sein d'un réseau cible comme point de départ pour progresser plus profondément dans cet environnement.

# Énumération

```
arp -a : Lister le cache ARP (qui est connu de l'hôte compromis)
ip a / ifconfig : Obtenir les adresses IP internes.
netstat -an : Vérifier les services d'écoute internes.
nmap -sT -sV <sous-réseau> : Analyse depuis l'intérieur.
```