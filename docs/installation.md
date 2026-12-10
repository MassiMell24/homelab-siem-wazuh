# Guide d'installation du lab

Reproduire le homelab SIEM de zéro.

## Prérequis

- Un PC avec virtualisation activée (VT-x / AMD-V dans le BIOS), 14 Go de RAM minimum.
- VirtualBox.
- ISO Ubuntu Server 24.04 LTS.
- ISO Kali Linux.

## 1. Réseau du lab

Créer un réseau privé hôte (host-only) `vboxnet0` en `192.168.56.1/24`, serveur DHCP désactivé.

Plan d'adressage :

| Machine | IP |
|---|---|
| wazuh-server | 192.168.56.10 |
| endpoint-linux | 192.168.56.20 |
| kali | 192.168.56.40 |

Chaque VM a deux cartes : Adaptateur 1 en NAT (Internet), Adaptateur 2 en réseau privé hôte `vboxnet0` (lab isolé).

## 2. VM wazuh-server

- Ubuntu Server 24.04, 6 Go RAM, 4 CPU, disque 25 Go (extensible).
- À l'installation : clavier au bon layout, OpenSSH coché, aucun snap.
- IP fixe via netplan (`/etc/netplan/60-lab.yaml`) :

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.10/24]
```

- Empêcher cloud-init de réécrire le réseau :
```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

- Fuseau horaire identique sur toutes les VM (indispensable pour la corrélation) :
```bash
sudo timedatectl set-timezone Europe/Paris
```

## 3. Installation de Wazuh (tout-en-un)

```bash
sudo apt install -y tmux
tmux
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

Récupérer le mot de passe `admin` affiché à la fin. Dashboard : `https://192.168.56.10`.

Figer le dépôt pour éviter une mise à jour qui casse la compatibilité :
```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

## 4. VM endpoint-linux + agent

- Ubuntu Server 24.04, 2 Go RAM, 2 CPU, disque 20 Go, IP `192.168.56.20`.
- Déployer l'agent depuis le dashboard (Agents → Deploy new agent), serveur `192.168.56.10`.

## 5. VM kali

- Kali Linux, 2 Go RAM, 2 CPU, IP `192.168.56.40`.
- Hydra est inclus dans l'installation par défaut.

## 6. Règles et réponse active

- Copier le contenu de `rules/local_rules.xml` dans `/var/ossec/etc/rules/local_rules.xml` sur le serveur.
- Ajouter le bloc de `config/active-response.xml` dans `/var/ossec/etc/ossec.conf`, à l'intérieur de `<ossec_config>`.
- Redémarrer : `sudo systemctl restart wazuh-manager`.

## Notes de dépannage rencontrées

- **Manager en `failed (timeout)` au démarrage** : démarrage lent sous faible RAM. Augmenter le délai avec `sudo systemctl edit wazuh-manager` → `[Service]` / `TimeoutStartSec=300`.
- **Installation qui échoue sur « No space left on device »** : agrandir le disque virtuel (`VBoxManage modifymedium ... --resize`) puis `growpart` + `pvresize` + `lvextend -r` dans la VM.
- **`frequency` dans une règle** : valeur minimale 2 (1 fait planter le chargement des règles).
- **Snapshots VirtualBox** : les prendre VM éteinte, en garder peu. Un snapshot pris pendant l'installation de Wazuh peut gonfler le disque de plusieurs dizaines de Go.
