# Homelab SIEM — Détection et supervision avec Wazuh

Laboratoire de détection d'intrusion et de supervision de sécurité (SIEM), construit sur un environnement virtualisé. Ingestion et centralisation des logs de plusieurs machines, détection d'intrusion, corrélation de logs et réponse automatisée aux incidents.

**Compétences démontrées :** Wazuh, analyse de logs, détection d'intrusion (HIDS), écriture de règles de corrélation personnalisées, mapping MITRE ATT&CK, réponse active automatisée, administration Linux, virtualisation.

---

## Architecture du lab

| Machine | OS | IP (réseau lab) | Rôle |
|---|---|---|---|
| `wazuh-server` | Ubuntu Server | 192.168.56.10 | Manager + Indexer + Dashboard Wazuh (le SIEM) |
| `endpoint-linux` | Ubuntu Server | 192.168.56.20 | Machine supervisée (agent Wazuh installé) |
| `kali` | Kali Linux | 192.168.56.40 | Machine d'attaque (nmap, Hydra) |

Hyperviseur : VirtualBox. Chaque VM dispose de deux cartes réseau :
- **NAT** : accès Internet (mises à jour, téléchargement des paquets).
- **Réseau privé hôte** (`vboxnet0`, `192.168.56.0/24`) : réseau isolé du lab, où les machines communiquent et où les attaques sont menées sans impact sur le réseau réel.

```
                          Internet
                             |
                           (NAT)
                             |
   +-------------------------+-------------------------+
   |                         |                         |
+-----------------+  +-----------------+  +-----------------+
|  wazuh-server   |  | endpoint-linux  |  |      kali       |
|  192.168.56.10  |  |  192.168.56.20  |  |  192.168.56.40  |
|  SIEM (manager) |  |  Agent Wazuh    |  |  Attaquant      |
+-----------------+  +-----------------+  +-----------------+
         |                   |                   |
         +-------------------+-------------------+
              Réseau privé isolé 192.168.56.0/24
         (agent -> manager : logs | kali -> endpoint : attaque)
```

---

## Contenu du dépôt

| Chemin | Contenu |
|---|---|
| `docs/installation.md` | Guide de reproduction du lab de zéro |
| `docs/scenario-1-bruteforce-ssh.md` | Scénario 1 détaillé (attaque → détection → réponse) |
| `docs/captures/` | Captures d'écran des preuves |
| `rules/local_rules.xml` | Règle de corrélation personnalisée |
| `config/active-response.xml` | Configuration de la réponse active |

---

## Flux de fonctionnement

1. L'agent Wazuh installé sur `endpoint-linux` lit les logs locaux (authentification SSH, intégrité des fichiers, etc.) et les transmet **en temps réel** au manager sur `wazuh-server` (port 1514).
2. Le manager analyse chaque événement avec son moteur de règles et génère des alertes.
3. Les alertes sont stockées dans l'indexer et consultables via le dashboard web (`https://192.168.56.10`).
4. En cas d'alerte critique, le manager déclenche une **réponse active** sur l'agent (blocage de l'IP de l'attaquant via iptables).

---

## Scénario 1 : Détection et réponse à un brute force SSH

### Déroulé de l'attaque (point de vue attaquant, depuis Kali)

**Étape 1 — Reconnaissance (nmap)**
```bash
nmap -sV 192.168.56.20
```
Résultat : port 22 (SSH) ouvert.

**Étape 2 — Attaque par force brute (Hydra)**
```bash
hydra -l linux -P passwords.txt ssh://192.168.56.20 -t 4 -V
```
Hydra teste une liste de mots de passe contre le compte `linux` jusqu'à trouver le bon.

### Détection (côté Wazuh)

Le ruleset Wazuh par défaut détecte le brute force mais **plafonne au niveau 10**, ce qui ne déclenche pas de notification critique dans un vrai SOC. J'ai écrit une règle personnalisée pour escalader cette détection au **niveau 12** et déclencher une réponse active.

Fichier `local_rules.xml` (sur `wazuh-server`) :

```xml
<group name="local,syslog,sshd,">

  <rule id="100010" level="12" frequency="5" timeframe="120">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>SSH Brute Force: multiples échecs d'authentification depuis la même IP</description>
    <mitre>
      <id>T1110.001</id>
    </mitre>
  </rule>

</group>
```

Logique : si l'événement `5760` (échec d'authentification SSH) se produit **5 fois en 120 secondes depuis la même IP source**, l'alerte monte au niveau 12 et est taguée MITRE **T1110.001 (Brute Force: Password Guessing)**.

### Réponse active (blocage automatique)

Configuration dans `ossec.conf` (sur `wazuh-server`) :

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100010</rules_id>
  <timeout>120</timeout>
</active-response>
```

Dès que la règle 100010 se déclenche, Wazuh ordonne à l'agent de bloquer l'IP de l'attaquant via iptables pendant 120 secondes.

### Preuves

- L'alerte niveau 12 (rule 100010) et l'action `firewall-drop` (rule 651) apparaissent dans le dashboard.
- Le log `/var/ossec/logs/active-responses.log` montre les commandes `add` (blocage) puis `delete` (déblocage après 120s) horodatées.
- Sur `endpoint-linux`, `iptables -L -n` montre la règle `DROP` active contre `192.168.56.40`.
- Depuis Kali, `ping 192.168.56.20` échoue à 100% pendant le blocage : l'attaquant est coupé de sa cible.

### Chaîne SOC complète démontrée

```
Reconnaissance (nmap)
   -> Attaque (Hydra brute force)
      -> Détection (règle de corrélation : fréquence + même IP)
         -> Escalade en criticité (niveau 12)
            -> Mapping MITRE ATT&CK (T1110.001)
               -> Réponse active automatique (blocage iptables)
                  -> Attaquant banni du réseau
```

---

## Notes techniques apprises

- **Moteur de règles en arbre** : Wazuh organise ses règles en arbre parent-enfant. Une règle enfant (`if_matched_sid`) n'est évaluée que si l'événement courant appartient déjà à la branche du parent. Les événements d'échec (`5760`) et de succès (`5715`) sont dans des branches distinctes, ce qui rend la corrélation inter-branches (« succès après échecs ») non triviale. J'ai donc choisi d'escalader le brute force lui-même, approche plus fiable et recommandée.
- **`/var/ossec/`** : dossier d'installation de Wazuh, nommé ainsi par héritage d'OSSEC, le projet dont Wazuh est un fork.
- **Centralisation des logs** : les événements transmis au manager en temps réel restent disponibles même si l'attaquant efface les logs locaux de l'endpoint après intrusion. C'est la défense fondamentale contre l'anti-forensique.

---

## Prochaines étapes

- [ ] FIM (File Integrity Monitoring) : détection de modification/suppression de fichiers sensibles (`/etc/passwd`, `/var/log/auth.log`) — scénario anti-forensique (MITRE T1070).
- [ ] Détection de vulnérabilités sur les endpoints.
- [ ] Suricata (IDS réseau) remontant ses alertes dans Wazuh.
- [ ] Stack ELK en parallèle pour l'ingestion de logs complémentaires.
- [ ] Endpoint Windows + Sysmon.
