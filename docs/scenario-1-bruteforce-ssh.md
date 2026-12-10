# Scénario 1 — Détection et réponse à un brute force SSH

## Objectif

Simuler une attaque par force brute SSH depuis une machine Kali contre un endpoint Linux supervisé par Wazuh, détecter l'attaque, l'escalader en alerte critique, la mapper au framework MITRE ATT&CK, et déclencher une réponse automatique bloquant l'attaquant.

**Technique MITRE ATT&CK :** T1110.001 — Brute Force: Password Guessing.

---

## 1. Reconnaissance

Depuis Kali, scan du endpoint pour identifier les services exposés :

```bash
nmap -sV 192.168.56.20
```

Le port 22 (SSH) est ouvert. C'est la surface d'attaque.

> _[Insérer capture : résultat nmap montrant le port 22 ouvert]_

---

## 2. Attaque par force brute

Préparation d'une liste de mots de passe (plusieurs mauvais + le bon, pour simuler un brute force réussi) :

```bash
cat passwords.txt
# 123456
# password
# azerty123
# ...
# <mot de passe réel>
```

Lancement de l'attaque avec Hydra :

```bash
hydra -l linux -P passwords.txt ssh://192.168.56.20 -t 4 -V
```

- `-l linux` : nom d'utilisateur ciblé
- `-P passwords.txt` : liste de mots de passe
- `-t 4` : 4 tentatives en parallèle
- `-V` : affichage de chaque tentative

![Attaque Hydra](captures/02-hydra.png)

---

## 3. Détection côté Wazuh

### Logs bruts générés sur l'endpoint

Les tentatives échouées sont enregistrées dans `/var/log/auth.log` :

```
sshd-session: Failed password for linux from 192.168.56.40 port XXXXX ssh2
```

L'agent Wazuh transmet ces lignes au manager, qui les classe sous le SID `5760` (`sshd: authentication failed`, niveau 5).

### Problème du ruleset par défaut

La détection de brute force intégrée plafonne au **niveau 10**, insuffisant pour déclencher une alerte critique dans un SOC.

### Règle personnalisée

Ajoutée dans `/var/ossec/etc/rules/local_rules.xml` :

```xml
<rule id="100010" level="12" frequency="5" timeframe="120">
  <if_matched_sid>5760</if_matched_sid>
  <same_source_ip />
  <description>SSH Brute Force: multiples échecs d'authentification depuis la même IP</description>
  <mitre>
    <id>T1110.001</id>
  </mitre>
</rule>
```

Déclenchement : 5 échecs d'authentification depuis la même IP en 120 secondes → alerte **niveau 12**, taguée T1110.001.

![Alerte niveau 12 et réponse active](captures/04-dashboard-niveau12-et-reponse.png)

---

## 4. Réponse active (blocage automatique)

### Configuration

Dans `/var/ossec/etc/ossec.conf` :

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100010</rules_id>
  <timeout>120</timeout>
</active-response>
```

### Résultat observé

**Log d'action** (`/var/ossec/logs/active-responses.log`) :

![Log de la réponse active](captures/07-active-response-log.png)

La commande `add` bloque l'IP, puis `delete` la débloque 120 secondes plus tard (timeout).

**Règle iptables active** (sur l'endpoint, pendant le blocage) :
```
Chain INPUT (policy ACCEPT)
DROP  all  --  192.168.56.40  0.0.0.0/0
```

![Règle iptables DROP](captures/05-iptables-drop.png)

**Vérification de l'effet** (depuis Kali, pendant le blocage) :
```
ping -c 3 192.168.56.20
3 packets transmitted, 0 received, 100% packet loss
```

L'attaquant est totalement coupé de sa cible.

![Ping bloqué depuis Kali](captures/06-ping-bloque.png)

---

## 5. Chaîne complète démontrée

```
Reconnaissance (nmap)
  -> Attaque (Hydra brute force)
    -> Détection (corrélation : fréquence + même IP)
      -> Escalade niveau 12
        -> Mapping MITRE ATT&CK (T1110.001)
          -> Réponse active (blocage iptables)
            -> Attaquant banni du réseau
```

---

## 6. Choix et arbitrages (points d'entretien)

- **Timeout de 120s plutôt que blocage permanent** : un blocage temporaire évite de se verrouiller soi-même sur un faux positif. Un blocage permanent conviendrait à une menace confirmée. Savoir arbitrer entre les deux relève de l'analyse SOC.
- **Escalade du brute force plutôt que corrélation « succès après échecs »** : le moteur de règles Wazuh fonctionne en arbre parent-enfant. Les événements d'échec et de succès sont dans des branches distinctes, ce qui rend la corrélation inter-branches peu fiable. Escalader le brute force est l'approche robuste et recommandée.
