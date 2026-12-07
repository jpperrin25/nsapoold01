# Piscine SysAdmin — Day 01 : Debian et sécurisation

Première journée du bootcamp SysAdmin Epitech : installer un serveur Debian, administrer les comptes et sécuriser les accès réseau.

## Travail réalisé

- Installation de Debian 13.8 sans bureau dans VirtualBox, avec partitionnement séparé pour `/`, `/home`, `/var` et la swap.
- Préparation de l'administration avec APT et `sudo`.
- Création des utilisateurs `marvin` et `zaphod`, du groupe `H2G2` et du dossier partagé `HeartOfGold` ; vérification des identités et permissions.
- Configuration d'OpenSSH sur le port **4242**, avec authentification par clé et interdiction des connexions root et de l'utilisateur `zaphod`.
- Mise en place de Fail2ban pour protéger SSH ; correction finale du seuil `maxretry` à **3** après retour de l'autograder.
- Configuration de nftables : filtrage par défaut, maintien de SSH et des flux nécessaires à DNS et aux mises à jour.

## Vérifications et résultat

Contrôle des comptes, de la configuration SSH effective, des règles réseau et de la connectivité. Les tests Epitech rapportés en fin de journée valident **8/8 exercices**.

**Outils :** Debian · VirtualBox / VBoxManage · Bash · APT · OpenSSH · Fail2ban · nftables.

## À propos de ce dépôt

Ce dépôt présente le travail réalisé dans le laboratoire. Les machines virtuelles, disques, clés privées et mots de passe ne sont pas versionnés.

**Auteur :** Jean-Philippe Perrin.
