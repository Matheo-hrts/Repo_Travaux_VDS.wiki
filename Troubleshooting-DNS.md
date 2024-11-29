# Situation 1 :

## Identification du problème

Lors d'un ping vers un domaine externe le ping n'aboutis pas comme visible ci-dessous :

![Problem_resolver](https://github.com/user-attachments/assets/fb31725d-46ad-4ebb-9491-d31d6bc4327a)

## Collecte des symptomes

En utilisant un dig on comprend quel est le problème venant du résolveurs : 

![verif_problem_resolver](https://github.com/user-attachments/assets/dd5542cc-7cbd-48f9-b4ec-6e8db0e4690f)

Le dig indique un problème venant de la récursion

**Liste des outils :** la console des différents serveurs et du client.

## Description du problème 

En allant dans le fichier named.conf en utilisant la commande `nano /etc/bind/named.conf` dans le résolveur on vois ceci : 

![Problem_recurs_resolver](https://github.com/user-attachments/assets/e068e771-cb16-48a2-a93a-88fd3347a253)

La récursion prend les demandes du réseaux `192.168.1.0/24` or le réseaux nécéssaires est `192.168.0.0/24` comme affichier ci-dessous : 

![preuve_ip_reseau](https://github.com/user-attachments/assets/0cd23b7b-3c75-4a59-98cf-585b330f5541)

Le résolveur ne traitait donc aucune des demandes du réseaux.

## Proposition de solution 

Pour résoudre le problème il suffit de changer l'ip du réseaux `192.168.1.0/24` en `192.168.0.0/24` dans le fichier `named.conf` du résolveur : 

![resolution_named_resolveur](https://github.com/user-attachments/assets/b020165b-50ce-44fb-9551-2305abd10a8a)

Les différent dig et ping ensuite fonctionne :

![preuve_fonctionnement1](https://github.com/user-attachments/assets/c743f529-d988-422f-880e-178f4e19966d)

![preuve_fonctionnement2](https://github.com/user-attachments/assets/be98ee52-fe75-4f9c-acec-343bd9f6a18a)

![preuve_fonctionnement3](https://github.com/user-attachments/assets/27e1aa2a-8599-469d-b3b8-b7e8212ee150)


# Situation 2 :

## Identification du problème

Le résolveur fonctionne car un ping vers un domaine externe fonctionne comme visible ci dessous : 

![Preuve_resolveur_fonctionnel](https://github.com/user-attachments/assets/497830e2-7b65-4a1b-a738-5408f990ce38)

Les ping vers `woodytoys.lab` eux n'aboutisse pas : 

![Probleme_woodytoys](https://github.com/user-attachments/assets/967f7e78-b141-44b9-b3fc-99043d3a1f6a)

## Collecte des symptomes

Un dig direct vers le SOA ne fonctionne pas non plus ce qui indique que le problème pourrais venir du SOA directement : 

![Dig_problem_SOA](https://github.com/user-attachments/assets/33b80587-19de-4893-bd86-0dbe186bc105)

en écoutant la discussion entre le résolveur et le SOA lorsqu'on fait un `ping www.woodytoys.lab` on remarque que le résolveur connais bien l'addresse du SOA mais que le SOA lui répond que le port est inateignable : 

![Probleme_communication_resolveur_SOA](https://github.com/user-attachments/assets/a789e2a1-e04d-433f-801a-b289c4affd3e)

Le problèmes viens donc du SOA.

**Liste des outils :** Wirshark, la console des différents serveurs et du client.

## Description du problème 

De le fichier fichier `named.conf` du SOA ouvert avec la commande `nano /etc/bind/named.conf` on remarque que le SOA n'écoute que son loopback ce qui empèche les requète d'aboutir : 

![Probleme_lisen_SOA](https://github.com/user-attachments/assets/ecc33936-7f1e-41ea-9260-3b8f605f9193)

## Proposition de solution 

Pour résoudre ce problème ils suffit de rajouter l'addresse du réseau (`192.168.0.0/24`) dans `listen-on {}` du `named.conf` du SOA :

![Solution_listen_SOA](https://github.com/user-attachments/assets/1d951530-a073-463f-814c-2eeb7d67a767)

Après avoir cela les demandes sont traitée par le SOA et le domaine `woodytoys.com` est atteignable :

![Preuve_fonctionnement1](https://github.com/user-attachments/assets/9abd0f73-947f-4025-89a5-5e40de044880)

![Preuve_fonctionnement2](https://github.com/user-attachments/assets/27cbaa89-24d1-4db6-8d23-9813bbcf1905)


# Situation 3 :

## Identification du problème

Le résolveur est fonctionnel car lors d'un ping vers un domaine externe celui-ci aboutis : 

![Preuve_resolveur_fonctionnel](https://github.com/user-attachments/assets/4eda518a-2a1c-4e06-9fe3-e8823423cc43)

Lors d'un ping vers `www.woodytoys.lab` celui-ci n'aboutit pas car ils sont "inconnus" : 

![Probleme_woodytoys](https://github.com/user-attachments/assets/eb079250-5853-4f65-ae67-b97e187395d7)

## Collecte des symptomes

Lors d'un dig directement vers `www.woodytoys.lab` celui-ci renvoie une erreur de domaine : 

![problem_dig_normal](https://github.com/user-attachments/assets/0e75feba-7af5-4400-a237-09d770998463)

Cependant lors d'un dig vers le SOA celui-ci fonctionne sans erreur : 

![dig_SOA_fonctionnel](https://github.com/user-attachments/assets/f748626d-af12-4841-8e13-f5ecf91e5656)

En consultant une empreinte wireshark entre le résolveur et le client on se rend compte que le résolveur ne connais pas `www.woodytoys.lab` :

![probleme_communication_resolveur_SOA](https://github.com/user-attachments/assets/b27c9330-0df5-4bd4-b1f1-39ce913c5cc9)

**Liste des outils :** Wirshark, la console des différents serveurs et du client.

## Description du problème 

De le fichier fichier `named.conf` du résolveur ouvert avec la commande `nano /etc/bind/named.conf` on remarque que les zones du SOA ne sont pas indiquée dans le résolveur : 

![zone_manquante](https://github.com/user-attachments/assets/29e8f260-d78d-4e0c-9a3c-fc4a21bcf249)

Par conséquant le résolveur ne saurais trouver la zone `woodytoys.lab`.

## Proposition de solution 

Pour résouldre cela ils suffit d'indiquer les zones le `named.conf` du résolveur comme ci-dessous : 

![Solution_ajout_zone](https://github.com/user-attachments/assets/82152ac2-4f69-4412-a2ad-6ae51cdb6da2)

Après cela tout est de nouveau fonctionnel : 

![Preuve_fonctionnement1](https://github.com/user-attachments/assets/aa81b84c-0b94-42df-8682-a8da7e72b4c4)

![Preuve_fonctionnement2](https://github.com/user-attachments/assets/cf184121-88cc-477c-b607-849994610e56)

![Preuve_fonctionnement3](https://github.com/user-attachments/assets/3adaac16-d783-40bd-98e0-019b6e9cfe8f)
