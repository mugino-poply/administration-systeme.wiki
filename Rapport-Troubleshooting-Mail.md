# Rapport Troubleshooting Mail exercice 1

- Auteur : Hippolyte AMORY
- Date : 17/12/2025
- Usage des IAGs : Non

---

## 1. Bug Report

Le bug se produit sur la configuration suivante:

<img width="865" height="621" alt="Capture d’écran 2025-12-17 à 16 30 04" src="https://github.com/user-attachments/assets/b840e676-008c-49cf-badf-d8f3dc38d699" />

Client: poste « direction » sous Ubuntu 20.04, poste « atelier » sous Ubuntu 20.04, mutt installé
Serveur: Postfix sur la machine mail.woodytoys.lab, port SMTP 25.

Je me connecte à l'utilisateur toto sur le poste « direction », et à l'utilisateur tutu sur le poste « atelier ».

Lorsque je lance depuis le compte toto la commande ```mutt``` et que j'essaye d'envoyer un mail à tutu, j'ai le message d'erreur suivant:

```bash
SMTP session failed: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied
```

<img width="1015" height="579" alt="Capture d’écran 2025-12-17 à 16 58 53" src="https://github.com/user-attachments/assets/22f02b7a-73cd-4934-b147-1d60bdb104b4" />

Je décide alors d'effectuer les mêmes opérations sur la machine tutu. Même chose.

```bash
SMTP session failed: 554 5.7.1 <toto@woodytoys.lab>: Recipient address rejected: Access denied
```

---

## 2. Collecte des symptômes

### Outil 1: mutt (envoi SMTP)

**Machine:** poste directeur (connecté avec toto).

**Etapes:**

1. Je lance la commande ```mutt```
2. ```m``` pour écrire un mail
3. Destinataire: tutu@woodytoys.lab
4. Je remplis le sujet + le corps du mail
5. ```y``` pour envoyer le mail

**Output attendu en situation normale:** mutt établit une session SMTP avec mail.woodytoys.lab (port 25), envoie le message, puis affiche quelque chose du genre « Mail sent. ». Le destinataire reçoit ensuite le mail dans sa boîte

**Output obtenu:**

```bash
SMTP session failed: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied
```

**Déduction:** Le message d'erreur est une réponse du serveur à la commande RCPT TO, donc:
* mutt a réussi à ouvrir une connexion TCP vers mail.woodytoys.lab sur le port SMTP (sinon je n’aurais pas de code SMTP du tout)
* le dialogue SMTP a commencé correctement


### Outil 2 : Wireshark

**Machine:** écoute entre le poste du directeur et le serveur mail

**Filtre:** ```tcp.port==25```

**Output attendu:** séquence HELO/EHLO; MAIL FROM; RCPT TO; DATA

**Output obtenu :**

<img width="1372" height="364" alt="Capture d’écran 2025-12-17 à 18 02 10" src="https://github.com/user-attachments/assets/8239bfef-b020-464b-9fe3-cdde590c446d" />


Je constate que la séquence s'arrête après la trame du RCPT TO (trame 33), pour laquelle je reçois la réponse suivante (trame 34)

```bash
SMTP session failed: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied
```

**Déduction:** le dialogue SMTP a bien débuté correctement, comme déduit avec """mutt""" au point précédent.


### Outil 3 : netstat

**Machine:** serveur mail

**Commande:** ```netstat -nlptu```

**Output attendu = output obtenu :**

<img width="989" height="113" alt="Capture d’écran 2025-12-17 à 17 51 38" src="https://github.com/user-attachments/assets/768345ab-ec28-4d27-af90-0b475bcbe43c" />


**Déduction:** le service SMTP écoute bien partout sur le port 25, ce n'est donc pas ça le problème.
 

### Outil 4 : les logs

**Machine:** mail

**Commande:** ```tail -f /var/log/postfix.log```

**Output attendu:** entrée de log montrant une connexion depuis le client et un status=sent

**Output obtenu :** 

<img width="1155" height="531" alt="Capture d’écran 2025-12-17 à 18 13 28" src="https://github.com/user-attachments/assets/a60a24b9-f45c-426f-a9e9-0bb5c21f1dbf" />

On constate la ligne suivante:

```bash
Dec 17 17:12:48 mail postfix/smtpd[888]: NOQUEUE: reject: RCPT from unknown[192.168.0.11]: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied; from=<toto@woodytoys.lab> to=<tutu@woodytoys.lab> proto=SMTP helo=<directeur.woodytoys.lab>
```

**Déduction:** NOQUEUE signifie que le message est refusé avant d'entrer dans la file, aucune livraison du mail n'est tentée

---

## 3. Identification et description du problème

### Synthèse des indices

* Le réseau fonctionne (connexion TCP au port 25 OK)
* Le serveur SMTP répond
* Ce qu’il refuse, ce n’est pas la connexion, mais le destinataire local tutu@woodytoys.lab / toto@woodytoys.lab, avec « Access denied »

### Hypothèse

Le serveur Postfix n’accepte pas les adresses tutu@woodytoys.lab et toto@woodytoys.lab comme destinataires locaux, probablement dû à un problème de configuration.

**Liens avec les indices:**
* Dans les logs, le client sont vus comme unknown[192.168.0.10] et unknown[192.168.0.11]. Postfix les voit comme externes.
* Le message ```554 5.7.1 ... Recipient address rejected: Access denied``` montre que Postfix refuse la commande RCPT TO pour ces adresses précises

### Vérification

<img width="682" height="444" alt="Capture d’écran 2025-12-17 à 18 32 40" src="https://github.com/user-attachments/assets/b048c471-1c74-48f6-93cb-0a9279f67212" />


Je constate ici que dans la ligne 
```bash
mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128
```
on devrait avoir 192.168.0.0/24, et qu'on a 182.168.0.0/24

---

## 4. Proposition de solution

### Changements à effectuer: 

On remplace la ligne 
```bash
mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128
```
par la ligne
```bash
mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128
```

<img width="811" height="533" alt="Capture d’écran 2025-12-17 à 18 37 32" src="https://github.com/user-attachments/assets/7bf71410-ebb7-4944-ad0a-545c1d002083" />


### Preuve que le problème est résolu

**Avant envoi:**

<img width="807" height="579" alt="Capture d’écran 2025-12-17 à 18 43 15" src="https://github.com/user-attachments/assets/929288d4-1f11-4276-8b82-3c67a624162f" />


**Mail envoyé par toto:**

<img width="801" height="576" alt="Capture d’écran 2025-12-17 à 18 43 34" src="https://github.com/user-attachments/assets/469660bb-91d5-49dc-8bd8-5ee1d36b87a2" />


**Mail reçu par tutu:**

<img width="810" height="574" alt="Capture d’écran 2025-12-17 à 18 44 09" src="https://github.com/user-attachments/assets/77465931-289a-442a-a907-40f0e13c4109" />
