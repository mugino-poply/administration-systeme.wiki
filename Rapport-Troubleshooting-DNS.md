# Rapport Troubleshooting DNS 2

- Auteur : Hippolyte AMORY
- Date : 26/11/2025
- Usage des IAGs : Non

---

## 1. Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.

Il doit donc contenir les informations suivantes :

- Description du système sur lequel le bug s'est produit (quel OS dans quelle version, quel logiciel dans quelle version, etc.).
- Les circonstances dans lesquelles le bug s'est produit (quelles étapes pour arriver au bug ? Quels inputs ?)
- Le bug observé : description du résultat obtenu par rapport au résultat normalement attendu.

Le bug se produit sur une machine sous Ubuntu 20.04.6 LTS dans GNS3.
J'ai essayé de ping www.google.com tout se passe bien, mais lorsque j'essaye de ping www.woodytoys.lab j'ai l'output suivant: "ping: www.woodytoys.lab: Name or service not known". Je suis normalement censé pouvoir ping normalement.

---

## 2. Collecte des symptômes

Je commence par faire un dig @192.168.0.2

[image dig]

Tout semble normal. Je vais donc ensuite voir les logs du résolveur, qui s'affichent en console car j'avais lancé named avec le paramètre -g.

[image logs res]

J'y constate une erreur: "network unreachable resolving 'www.woodytoys.lab' ... "

Je décide ensuite de lancer la commande "named-checkconf" sur le résolveur. Je constate que l'ouptut est le suivant: "inherited 'forward first;' for rfc1918 zone '0.168.192.in-addr.arpa' - did you want 'forward only;'?"

[image named-checkconf]

Cela concerne les requêtes inverses, mais il y a également un soucis pour les requêtes directes, donc je vais approfondir encore.

Je lance alors une capture Wireshark entre le switch et le résolveur.

[image trace Wireshark]

On observe que le résolveur a l'erreur "port unreachable", quand il essaie de joindre le SOA. Le fichier de configuration "named.conf" est probablement mal configuré, car c'est là qu'on rend les ports accessibles ou non.

---

## 3. Identification et description du problème

Je vais voir dans le fichier de configuration du résolveur.

[image named.conf resolv]

Première erreur: empêche la résolution DNS inverse, car les requêtes sont mal redirigées.

[image named.conf soa]

Deuxième erreur: Le port d'écoute est configuré sur 127.0.0.1, alors que la requête venait du résolveur sur "192.168.0.2". Le SOA rejette donc la requête.


---

## 4. Proposition de solution

### Changements à effectuer: 
* Premier problème : ajouter "forward only;" dans la zone "0.168.192.in-addr.arpa" du fichier named.conf du résolveur.

[image named.conf résolveur résolu]

* Deuxième problème : mettre 192.168.0.2 ou any dans les accolades du "listen-on" à la place de 127.0.0.1

[image named.conf soa résolu]

### Preuve que le problème est résolu
* Premier problème : on fait un dig -x 192.168.0.4

[image dig]

* Deuxième problème : on fait un ping sur l'intranet, et sur internet pour être sur que tout fonctionne.

[image pings]