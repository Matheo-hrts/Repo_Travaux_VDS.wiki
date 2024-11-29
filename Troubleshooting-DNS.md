# Situation 1 :

## Identification du problème

Lors d'un ping vers une ip externe celui-ci abouti ce qui indique que le DHCP indique bien le routeur et donne une ip fonctionnelle au client comme visible ci dessous : 

![Verif_DHCP_fonctionnel](https://github.com/user-attachments/assets/ea174687-29d0-4371-8573-a68f78fde2ac)

Lors d'un ping vers un domaine le ping n'aboutis pas comme visible ci-dessous :

![Problem_resolver](https://github.com/user-attachments/assets/fb31725d-46ad-4ebb-9491-d31d6bc4327a)

Un dig est fait pour comprendre quel est le problème venant du résolveurs : 

![verif_problem_resolver](https://github.com/user-attachments/assets/dd5542cc-7cbd-48f9-b4ec-6e8db0e4690f)

Le dig indique un problème venant de la récursion

Liste des outils : les consoles des différents serveurs et du client.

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



## Description du problème 



## Proposition de solution 



# Situation 3 :

## Identification du problème



## Description du problème 



## Proposition de solution 

