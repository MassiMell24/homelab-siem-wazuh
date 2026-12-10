# Captures d'écran — Scénario 1 (brute force SSH)

Référencées dans `../scenario-1-bruteforce-ssh.md`.

## Incluses dans ce dépôt

| Fichier | Contenu | Source |
|---|---|---|
| `02-hydra.png` | Attaque Hydra contre l'endpoint (brute force SSH réussi) | Rendu terminal (données réelles du lab) |
| `03-dashboard-niveau10.png` | Dashboard Wazuh : règle 100010 qui se déclenche | Capture réelle du dashboard |
| `04-dashboard-niveau12-et-reponse.png` | Dashboard : alerte niveau 12 + réponse active `firewall-drop` (rule 651) | Capture réelle du dashboard |
| `05-iptables-drop.png` | `iptables -L -n` sur l'endpoint : règle DROP contre 192.168.56.40 | Rendu terminal (données réelles) |
| `06-ping-bloque.png` | `ping` depuis Kali : 100% packet loss pendant le blocage | Rendu terminal (données réelles) |
| `07-active-response-log.png` | `active-responses.log` : commandes `add` puis `delete` horodatées | Rendu terminal (données réelles) |

Les images « rendu terminal » reconstituent proprement les sorties réelles produites pendant le lab. Les deux captures du dashboard sont des copies d'écran réelles.

## À ajouter toi-même (facultatif)

| Fichier | Écran |
|---|---|
| `01-nmap.png` | `nmap -sV 192.168.56.20` (port 22 ouvert) — à capturer, cette sortie n'a pas été conservée |

## Remarque

Les IP sont des adresses privées de lab (`192.168.56.x`), elles ne révèlent rien de sensible et montrent que tu sais lire une alerte complète de bout en bout.
