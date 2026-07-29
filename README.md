# 🛡️ TP Wazuh SIEM / HIDS - Déploiement et Détection d'Attaque

Ce projet présente la mise en place, la configuration et la validation d'une solution de supervision et de détection d'intrusions **Wazuh** dans un environnement virtualisé.

---

## 🛠️ Architecture du Lab

| Composant | Rôle | Système d'exploitation / IP |
| :--- | :--- | :--- |
| **Wazuh Server** | Serveur SIEM / HIDS centralisé | Linux (192.168.8.133) |
| **Agent Supervisé** | Machine cible surveillée (`HERVASS`) | Windows |
| **Machine Attaquante** | Simulation de reconnaissance réseau | Kali Linux |

---

## 🚀 Étape du Travail Pratique

### 1. Déploiement & Connexion de l'Agent
* Installation de l'agent Wazuh sur l'hôte Windows (`HERVASS`).
* Vérification de l'établissement de la liaison sécurisée avec le manager Wazuh.

### 2. Surveillance d'Intégrité des Fichiers & Registre (FIM)
* Activation du module **File Integrity Monitoring**.
* Détection et journalisation des modifications apportées aux clés de registre système sensibles (`HKEY_LOCAL_MACHINE`).

### 3. Simulation d'Attaque / Reconnaissance
* Lancement d'un balayage de ports agressif depuis Kali Linux à l'aide de **Nmap** :
  ```bash
  sudo nmap -Pn -sV -p 1-1000 172.18.192.1
