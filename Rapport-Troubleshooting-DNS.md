# Rapport Troubleshooting DNS exercice 2

- Auteur : Hippolyte AMORY
- Date : 26/11/2025
- Usage des IAGs : Non

---

## 1. Bug Report

Le bug se produit sur une machine sous Ubuntu 20.04.6 LTS dans GNS3:

<img width="865" height="621" alt="image" src="https://github.com/user-attachments/assets/c3929e87-c932-410a-9b4a-57bf98c9da6e" />

J'ai essayé de ping www.google.com tout se passe bien, mais lorsque j'essaye de ping www.woodytoys.lab j'ai l'output suivant: 
```bash
ping: www.woodytoys.lab: Name or service not known
```
Je suis normalement censé pouvoir ping normalement.

---

## 2. Collecte des symptômes

Je commence par faire un dig @192.168.0.2 (adresse du résolvez)

<img width="1282" height="522" alt="Capture d’écran 2025-11-26 à 17 04 41" src="https://github.com/user-attachments/assets/563231c7-951e-42dc-a62e-c3784395391f" />


Quelque chose est étrange: on peut voir dans la section authority que le SOA est un root server, or le SOA est interne. 
Je vais ensuite voir les logs du résolveur, qui s'affichent en console car j'avais lancé ```named``` avec le paramètre -g.


<img width="1377" height="868" alt="Capture d’écran 2025-11-26 à 17 07 13" src="https://github.com/user-attachments/assets/5d6fc30b-ab52-4861-8aa8-51332b5622ee" />


J'y constate une erreur: 
```bash
network unreachable resolving 'www.woodytoys.lab' ...
```

Je décide ensuite de lancer la commande ```named-checkconf``` sur le résolveur. Je constate que l'ouptut est le suivant: 
```bash
inherited 'forward first;' for rfc1918 zone '0.168.192.in-addr.arpa' - did you want 'forward only;'?
```


<img width="707" height="483" alt="Capture d’écran 2025-11-26 à 17 14 42" src="https://github.com/user-attachments/assets/c3e6ba81-f77d-4c7f-961c-2805fb681a14" />


Cela concerne les requêtes inverses, mais il y a également un soucis pour les requêtes directes, donc je vais approfondir encore.

Je lance alors une capture Wireshark entre le switch et le résolveur.

<img width="1298" height="462" alt="Capture d’écran 2025-11-26 à 17 53 27" src="https://github.com/user-attachments/assets/efa4a708-6b09-4748-909f-535164b09441" />


On observe que le résolveur a l'erreur "port unreachable", quand il essaie de joindre le SOA. Le fichier de configuration "named.conf" est probablement mal configuré, car c'est là qu'on rend les ports accessibles ou non.

---

## 3. Identification et description du problème

Je vais voir dans le fichier de configuration du résolveur.


<img width="1126" height="802" alt="Capture d’écran 2025-11-26 à 18 02 15" src="https://github.com/user-attachments/assets/eaa81e99-3708-4a27-b640-242c35129c87" />

Première erreur: empêche la résolution DNS inverse, car les requêtes sont mal redirigées.


<img width="1043" height="663" alt="Capture d’écran 2025-11-26 à 18 12 16" src="https://github.com/user-attachments/assets/12718690-bb70-4a4f-8d1f-2457185e360a" />


Deuxième erreur: dans la section ```listen-on``` qui définit les adresses IP locales sur lesquelles le serveur DNS accepte les requêtes, on remarque que seule l'adresse de loopback du DNS (127.0.0.1) est présente, alors que la requête vient de l'adresse ```192.168.0.2```. Le SOA rejette donc la requête.


---

## 4. Proposition de solution

### Changements à effectuer: 
* Premier problème : ajouter "forward only;" dans la zone "0.168.192.in-addr.arpa" du fichier named.conf du résolveur.

<img width="1114" height="822" alt="Capture d’écran 2025-11-26 à 18 24 24" src="https://github.com/user-attachments/assets/df6507ec-e333-47bc-bfef-e9b7a07a3b60" />


* Deuxième problème : mettre ```192.168.0.2``` dans les accolades du "listen-on" en plus de ```127.0.0.1```


<img width="1078" height="666" alt="Capture d’écran 2025-11-26 à 18 25 47" src="https://github.com/user-attachments/assets/acb8894c-a9ac-4717-8b66-1d0ca54cfd38" />


### Preuve que le problème est résolu
* Premier problème : on fait un ```dig -x 192.168.0.4```

<img width="813" height="578" alt="Capture d’écran 2025-11-26 à 18 29 43" src="https://github.com/user-attachments/assets/84e412b9-981a-4b7a-85ea-7a694b8bb45d" />


* Deuxième problème : on fait un ```ping``` sur l'intranet, et sur internet pour être sur que tout fonctionne.


<img width="969" height="326" alt="Capture d’écran 2025-11-26 à 18 30 25" src="https://github.com/user-attachments/assets/455c8836-a9e9-4b13-98d1-c0832f47dc81" />
