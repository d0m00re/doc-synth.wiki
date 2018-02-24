# IP TABLES

**Input** : packet entrant

**Output** : packet sortant

**Forward** : packet redirect

-P : politique
** couper toutes les connexions, peu importe le port ** : 

iptables -P OUTPUT DROP
iptables -P INPUT DROP 
iptables -P FORWARD DROP

## connexion etablie
### add rules
iptables -A INPUT -m state

## autoriser une connexion ssh
iptables -A INPUT -p tcp --dport 8 -j ACCEPT
