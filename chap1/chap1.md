En 1815, M. Charles-François-Bienvenu
Myriel était évêque de Digne. C’était un vieillard
d’environ soixante-quinze ans ; il occupait le
siège de Digne depuis 1806.

Merci Myriel Francois de mes 2 Merci à Stef pour cette charmante intro de mon premier chapitre j'espère qu'il vous sera utile entonces les amis pcq on doit marquer des goals Stephape de charles Eveques ne lui plairait pas la simple satif sur son diploooome n'est ce pas ouai c bon josiane il est 4h du mat :

# Automatisation et sécurisation d'une infrastructure SIEM 

## Introduction et contexte de notre projet

Notre objectif étant de déployer un SIEM (Security Information and Event Management) fonctionnel, basé sur Wazuh, sur une machine virtuelle Cloud (Oracle Cloud), au delà de la simple installation, il s'agissait de répondre à un besoin crucial en cybersécurité : la reproductibilité et la sécurisation des configurations.
Dans un environnement de production, un administrateur n'a pas le temps de configurer manuellement chaque serveur, d'autant plus que un nombre indéfini de configurations induit rapidement à des erreurs de manipulation.
C'est dans ce contexte que notre professeur nous a orienté vers l'utilisation d'Ansible, un outil d'automatisation incontournable dans le monde professionnel.
Ansible a donc été intégré à notre projet SIEM pour qu'il devienne une infrastructure résiliente et automatisée.
Ce chapitre du rapport détaille l'architecture du projet, le rôle d'Ansible et son intérêt dans un SIEM ainsi que la théorie appliquée revue à cet éffet pour la sécurisation des réseaux via iptables.

## Le SIEM Wazuh

### Architecture

Le SIEM déployé repose sur un système "All-in-One", il comprend trois briques principales : 

#### Wazuh Manager

On peut le considérer comme le cerveau du projet, c'est lui qui reçoit les logs, applique les règles de corrélation et génère les alertes de sécurité.

#### Wazuh Indexer

Basé sur OpenSearch (fork d'Elasticsearch), son rôle est de stocker les alertes et les logs de manière structurées ce qui permet d'accélérer les recherche.

#### Wazuh Dashboard

Basé sur OpenSearch Dashboards, il est notre interface web (via le port 443) et nous permet de visualiser notre tableau de bord.

### Le défit de l'équipe

Notre infrastructure devait être accessible par nous 3 et de manière sécurisée. Nous avons donc mis en place un réseau Mesh (Tailscale) pour réaliser un tunnel chiffré (WireGuard) et éviter d'exposer les ports SSH sur internet.

## Ansible 

### Son rôle

Ansible est un outil d'automatisation "agentless" (sans agent), contrairement à d'autres solutions qui nécessitent l'installation d'un logiciel sur chaque machine.
Ansible utilise simplement le protocole SSH pour communiquer avec les différents serveurs.
De cette façon, Ansible nous permet de faire de notre SIEM une infrastructure "IaC" (Infrastructure as Code).
Au lieu de configurer un serveur manuellement, on va décrire l'état final désiré dans un fichier texte, le Playbook, et Ansible se charge par la suite d'appliquer l'état souhaité.

#### Concepts clés

--> INVENTORY 
L'inventaire est un fichier qui va lister les machines cibles, regroupées par catégories.
ex: [local], [serveurs_web].

--> PLAYBOOK
C'est un fichier YAML qui contient la liste des tâches à exécuter, chaque tâche utilise un module.
ex: apt pour installer un paquet, iptables pour modifier le firewall.

--> IDEMPOTENCE
C'est le concept le plus important d'Ansible, à partir du moment où la configuration est bonne, un playbook peut être exécuté 1 fois ou 150 fois.
Quand c'est le cas Ansible ne modifiera rien, il affichera ok, à contrario, s'il manque quelque chose, il appliquera "changed".
C'est ce qui garanti que Ansible ne casse jamais une configuration qui existe déjà.

// ici j ai des capture de test mais j c pas como les mettre dans obsidian

## Interêt d'Ansible dans notre SIEM

Merci à Mr Bittich pour nous avoir suggérer l'intégration stratégique d'Ansible dans notre projet car elle nous a permis de : 

### Déployer des agent à l'échelle

Un SIEM n'est pas grand chose sans les agents installés sur les machines à surveiller.
Ansible nous permet de déployer l'agent Wazuh sur une dizaine voir centaine de serveurs en une seule commande, et nous garanti que chaque serveur est supervisé de la même manière.

### Hardening (durcissement)

La sécurité d'un serveur repose sur sa configuration (pare-feu, désactivation de services inutiles), Ansible permet d'appliquer un "standard de sécurité" à tous les serveurs du parc, évitant qu'un administrateur oublie d'ouvrir un port ou de fermer un accès.

### Reproductibilité en cas d'incident

Si un serveur est compromis et doit être reconstruit, Ansible permet de réappliquer la configuration de sécurité en quelques secondes, assurant une continuité de service et un état sécurisé immédiat.

## Théorie Officielle des Règles Iptables (Sécurité Réseau)

Pour que le SIEM soit accessible sans compromettre la sécurité, la maîtrise du pare-feu `iptables` (le framework Netfilter du noyau Linux) est indispensable.

### Le principe du "First Match" (Première correspondance)

iptables fonctionne avec des chaînes (notamment `INPUT` pour le trafic entrant). Le noyau parcourt la liste des règles **séquentiellement, de haut en bas**. Dès qu'un paquet correspond à une règle, l'action de cette règle est appliquée et **le parcours s'arrête**. Les règles suivantes ne sont jamais évaluées.

### Les Règles Universelles de Sécurité (Default Deny)

Pour sécuriser un serveur selon les standards (ANSSI, NIST), l'ordre des règles est crucial. Voici la structure type appliquée à notre VM :

#### Accepter le trafic établi  : Le trafic de retour (réponses du serveur) doit être autorisé pour ne pas couper les connexions en cours.
    
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT`
        
##### Accepter le Loopback  : Les services internes (comme Wazuh Indexer) communiquent via `127.0.0.1`. Bloquer le loopback détruirait le SIEM.
    
iptables -A INPUT -i lo -j ACCEPT`
        
##### Accepter les services essentiels : Seuls les ports nécessaires sont ouverts (SSH pour l'admin, 443 pour Wazuh).
    
iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
        
iptables -A INPUT -p tcp --dport 443 -j ACCEPT`
        
##### Refuser tout le reste (REJECT final)** : Le principe du "Default Deny". Tout ce qui n'a pas été autorisé est détruit.
    
    - `iptables -A INPUT -j REJECT --reject-with icmp-host-prohibited`
        

#### La position des règles : L'erreur classique

Sur les images Cloud (comme Oracle Ubuntu), une règle `REJECT` globale est présente par défaut à la fin de la chaîne `INPUT`. Si l'on ajoute une règle `ACCEPT` pour le port 443 **après** ce `REJECT` (action `append`), elle ne sera jamais lue.  
La bonne pratique consiste à **insérer** la règle avant le `REJECT` (action `insert` avec `rule_num`). C'est exactement ce que fait notre Playbook Ansible.

### Implémentation Pratique : Le Playbook de Durcissement

#### Structure du Playbook (`hardening.yml`)

Voici le code du Playbook qui automatise le durcissement de la VM SIEM :

yaml

- name: Durcissement de la VM SIEM
  hosts: local
  become: yes
  tasks:
    - name: 1. Installer Auditd (Audit de sécurité)
      apt:
        name: auditd
        state: present
    - name: 2. Ouvrir le port 443 pour Wazuh
      iptables:
        chain: INPUT
        protocol: tcp
        destination_port: "443"
        jump: ACCEPT
        action: insert
        rule_num: 5

### Explication des choix techniques

- **`become: yes`** : Élévation de privilèges. L'installation et la modification du pare-feu nécessitent les droits root.
    
- **Le module `apt`** : Il installe `auditd`. Ce choix n'est pas anodin : Auditd est le système d'audit natif de Linux. Wazuh l'utilise pour la surveillance de l'intégrité des fichiers (FIM). Un SIEM sans outil d'audit sur les serveurs est aveugle.
    
- **Le module `iptables`** : Il applique la règle pour le port 443. L'utilisation de `action: insert` et `rule_num: 5` respecte la théorie du "First Match". La règle est placée avant le `REJECT` global, garantissant l'accès au Dashboard Wazuh sans compromettre la sécurité globale du serveur.
    

### L'Idempotence en action

Lors du premier lancement du Playbook, Ansible installe le paquet (`changed`).  
Lors du second lancement, Ansible vérifie l'état du système et constate que le paquet est déjà installé et que la règle iptables est déjà présente. Il affiche alors `ok` sans modifier le système. C'est la garantie d'une infrastructure stable.

### Conclusion du chapitre de Josiane 

On dépasse le cadre de l'installation d'un SIEM en démontrant la mise en place d'une **infrastructure d'entreprise** 
##### Haute disponibilité et sécurité
Le SIEM est déployé sur une VM Cloud, accessible via un réseau Mesh (Tailscale) chiffré, et protégé par un pare-feu strict (iptables).
##### Automatisation
L'utilisation d'Ansible (Infrastructure as Code), introduite par les conseils avisés de notre professeur, garantit que la configuration de sécurité est reproductible, standardisée et exempte d'erreurs humaines.    
##### Supervision
L'installation d'Auditd prépare le terrain pour la remontée des logs de sécurité vers le Wazuh Manager.
