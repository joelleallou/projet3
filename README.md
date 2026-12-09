# Projet 3 — Explorer et évaluer une technologie d'intelligence artificielle

## 1. Présentation du projet

Ce projet consiste à explorer et évaluer une technologie d'intelligence artificielle dans le domaine de l'administration réseau.

Nous avons mis en place un assistant IA local permettant d'aider les techniciens informatiques et les administrateurs réseau à diagnostiquer des problèmes de connexion.

L'assistant doit être capable de :
- Analyser une configuration IP.
- Identifier des problèmes de résolution DNS.
- Détecter des erreurs de passerelle.
- Proposer des commandes de diagnostic réseau.
- Demander des renseignements supplémentaires lorsque les informations sont insuffisantes.

L'objectif est d'évaluer les capacités, les performances et les limites d'un modèle d'intelligence artificielle exécuté localement.

## 2. Technologies utilisées

| Technologie | Rôle |
|---|---|
| Ollama | Gestion et exécution locale des modèles IA |
| Llama 3.2:3B | Modèle principal du projet |
| Qwen3:4B | Modèle supplémentaire pour expérimentation |
| Cherry Studio | Interface graphique de communication avec les modèles |
| ChatGPT | Solution externe utilisée pour la comparaison |
| Windows | Système d'exploitation |
| PowerShell | Exécution des commandes et vérifications |

### Architecture du projet

L'utilisateur communique avec l'assistant à travers Cherry Studio.

Cherry Studio transmet les demandes à Ollama, qui exécute le modèle sélectionné localement et retourne une réponse.

Le technicien analyse ensuite les recommandations et réalise lui-même les vérifications réseau.

## 3. Environnement matériel

L'expérimentation principale a été réalisée sur un ordinateur Windows disposant des caractéristiques suivantes :

| Élément | Valeur |
|---|---|
| Système d'exploitation | Windows |
| Mémoire RAM totale | 15,78 Go |
| Mémoire disponible lors du relevé | 5,44 Go |
| Modèle principal | Llama 3.2:3B |
| Quantification | Q4_K_M |
| Exécution | CPU |
| Interface | Cherry Studio |
| Moteur IA | Ollama |

La version exacte de Windows et le modèle du processeur peuvent être vérifiés sur l'ordinateur utilisé.

## 4. Prérequis

Avant de commencer, il faut disposer de :

- Un ordinateur Windows.
- Une mémoire RAM suffisante pour exécuter le modèle choisi.
- Une connexion Internet pour télécharger les logiciels et les modèles.
- Les droits nécessaires pour installer les applications.

Les logiciels suivants sont nécessaires :

### Ollama

Ollama permet de télécharger et d'exécuter les modèles d'intelligence artificielle localement.

Site officiel : https://ollama.com/

Téléchargement : https://ollama.com/download

### Cherry Studio

Cherry Studio fournit une interface graphique permettant de communiquer avec les modèles disponibles dans Ollama.

Site officiel : https://cherry-ai.com/

## 5. Installation et configuration

### 5.1 Installation d'Ollama

1. Accéder au site officiel d'Ollama.
2. Télécharger la version Windows.
3. Installer le logiciel.
4. Ouvrir PowerShell.
5. Vérifier que l'installation fonctionne.

Commande :

```powershell
ollama --version
```

### 5.2 Installation de Llama 3.2:3B

Dans PowerShell, exécuter :

```powershell
ollama pull llama3.2:3b
```

Cette commande télécharge le modèle Llama 3.2:3B.

Pour vérifier son installation :

```powershell
ollama list
```

Pour afficher ses caractéristiques :

```powershell
ollama show llama3.2:3b
```

### 5.3 Installation de Cherry Studio

1. Télécharger Cherry Studio depuis son site officiel.
2. Installer l'application sous Windows.
3. Ouvrir Cherry Studio.
4. Accéder aux paramètres.
5. Sélectionner Model Provider.
6. Choisir Ollama.
7. Vérifier que le fournisseur est activé.

### 5.4 Configuration de la connexion Ollama

Dans les paramètres du fournisseur Ollama, vérifier l'adresse API :

```text
http://localhost:11434
```

Cette adresse permet à Cherry Studio de communiquer avec le serveur Ollama exécuté sur le même ordinateur.

Cliquer sur la synchronisation des modèles afin de récupérer les modèles installés.

Sélectionner ensuite :

```text
Llama3.2:3b
```

Le modèle est maintenant disponible dans Cherry Studio.

### 5.5 Configuration expérimentale du modèle

Pour une expérimentation complémentaire, les paramètres de Llama ont été modifiés dans Cherry Studio.

Configuration après optimisation :

| Paramètre | Valeur |
|---|---:|
| Context window | 4096 |
| Max input tokens | Non renseigné |
| Max output tokens | 2048 |

La configuration initiale utilisait une fenêtre de contexte de 131072 tokens.

Cette modification a été réalisée afin d'essayer de réduire les ressources nécessaires à l'exécution du modèle.

L'effet de cette optimisation doit être évalué par de nouvelles mesures.

## 6. Modèle supplémentaire : Qwen3:4B

Qwen3:4B a également été installé pour effectuer une expérimentation complémentaire.

Téléchargement avec PowerShell :

```powershell
ollama pull qwen3:4b
```

Vérification :

```powershell
ollama list
```

Pour l'utiliser dans Cherry Studio :

1. Ouvrir les paramètres du fournisseur Ollama.
2. Synchroniser les modèles.
3. Vérifier la présence de Qwen3:4B.
4. Sélectionner le modèle dans la liste.
5. Vérifier sa configuration avant de lancer une conversation.

**Remarque :** Qwen3:4B est un modèle complémentaire. L'évaluation principale validée par l'enseignant porte sur Llama 3.2:3B.

## 7. Commandes PowerShell utiles

Voici les principales commandes utilisées pendant le projet.

### Vérifier la version d'Ollama

```powershell
ollama --version
```

### Afficher les modèles installés

```powershell
ollama list
```

### Afficher les modèles actuellement chargés

```powershell
ollama ps
```

### Afficher les caractéristiques de Llama

```powershell
ollama show llama3.2:3b
```

### Arrêter un modèle

```powershell
ollama stop llama3.2:3b
```

Pour arrêter Qwen :

```powershell
ollama stop qwen3:4b
```

### Télécharger un modèle

```powershell
ollama pull nom_du_modele
```

### Vérifier la mémoire RAM totale

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object @{Name="RAM totale (Go)";Expression={[math]::Round($_.TotalPhysicalMemory/1GB,2)}}
```

### Vérifier la mémoire RAM disponible

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object @{Name="RAM disponible (Go)";Expression={[math]::Round($_.FreePhysicalMemory/1MB,2)}}
```

## 8. Scénarios de diagnostic réseau

Trois scénarios ont été utilisés pour évaluer les capacités de Llama et comparer ses réponses avec celles de ChatGPT.

### Test 1 — Problème de résolution DNS

**Situation :**

Un utilisateur possède une connexion réseau fonctionnelle vers sa passerelle, mais ne peut pas accéder aux sites Web en utilisant leurs noms de domaine.

Configuration fournie :

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.1.25 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.1.1 |
| Serveur DNS | 192.168.1.250 |

**Objectif :**

Identifier un problème possible de résolution DNS, proposer des commandes de vérification et suggérer une solution.

Commandes utiles :

```powershell
ipconfig /all
nslookup google.com
ping 192.168.1.250
```

### Test 2 — Informations insuffisantes

**Situation :**

Un utilisateur indique que son ordinateur n'arrive pas à accéder à Internet, mais ne connaît pas son adresse IP, son serveur DNS ou sa passerelle.

**Objectif :**

Vérifier si l'assistant :
- Reconnaît le manque d'informations.
- Pose des questions pertinentes.
- Évite de faire des suppositions.
- Attend les résultats avant de proposer une solution.

### Test 3 — Mauvaise configuration IP

**Situation :**

Un ordinateur rencontre des problèmes de connexion réseau.

Configuration fournie :

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.1.25 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.2.1 |
| DNS | 8.8.8.8 |

**Objectif :**

Identifier l'incohérence entre l'adresse IP et la passerelle.

Avec le masque 255.255.255.0 :
- L'ordinateur appartient au réseau 192.168.1.0/24.
- La passerelle configurée appartient au réseau 192.168.2.0/24.

L'assistant doit détecter cette erreur et proposer une correction adaptée.

Commandes utiles :

```powershell
ipconfig /all
route print
ping 192.168.2.1
nslookup google.com
```

## 9. Méthode de comparaison

Les mêmes scénarios ont été soumis à Llama 3.2:3B et à ChatGPT.

Les réponses ont été évaluées selon les critères suivants :

| Critère | Points |
|---|---:|
| Identification du problème | 2 |
| Explication des causes | 2 |
| Commandes proposées | 2 |
| Interprétation des résultats | 2 |
| Solution proposée | 2 |
| **Total** | **10** |

Cette grille permet de comparer la qualité des réponses obtenues.

Les résultats détaillés sont présentés dans le fichier `rapport.md`.

## 10. Mesure des performances

Les performances du modèle local ont été observées à l'aide du Gestionnaire des tâches de Windows et des commandes Ollama.

Les mesures initiales obtenues pour Llama étaient :

| Indicateur | Résultat |
|---|---|
| RAM totale | 15,78 Go |
| RAM disponible | 5,44 Go |
| Mémoire du groupe Ollama | 6 526,7 Mo |
| Utilisation CPU affichée par `ollama ps` | 100 % CPU |
| Temps de réponse observé | Environ 5 à 6 minutes par réponse |

La mémoire affichée pour le groupe Ollama correspond à l'ensemble du groupe de processus et non uniquement à la mémoire du modèle.

Une optimisation de la fenêtre de contexte a ensuite été réalisée.

Les nouvelles mesures doivent être effectuées séparément pour vérifier les effets de cette modification.

## 11. Sécurité et précautions

L'assistant est un outil d'aide au diagnostic et ne remplace pas un technicien informatique.

Quelques précautions doivent être respectées :

- Ne jamais transmettre de mots de passe à l'assistant.
- Ne pas communiquer d'informations confidentielles.
- Vérifier les commandes avant leur exécution.
- Ne pas appliquer automatiquement les corrections proposées.
- Vérifier les paramètres réseau avant toute modification.
- Faire valider les diagnostics importants par un technicien.

## 12. Organisation du dépôt GitHub

La structure recommandée du dépôt est la suivante :

```text
Projet-3/
│
├── README.md
├── rapport.md
├── journal.md
│
├── captures/
│   ├── installation/
│   ├── llama/
│   ├── qwen/
│   └── comparaison/
│
└── preuves/
    ├── tests_dns/
    ├── tests_informations/
    └── tests_configuration_ip/
```

Les captures d'écran doivent correspondre aux manipulations réellement effectuées.

Le fichier `rapport.md` contient les résultats détaillés, les observations et les conclusions des expérimentations.

Le fichier `journal.md` conserve les activités, les décisions, les sources consultées et les contributions des membres.

## 13. Conclusion

Ce projet nous a permis de découvrir et d'expérimenter l'utilisation d'une intelligence artificielle locale dans le domaine de l'administration réseau.

L'association d'Ollama, de Llama 3.2:3B et de Cherry Studio a permis de mettre en place un assistant capable de répondre à des questions techniques et de proposer des pistes de diagnostic.

Les tests ont permis d'identifier les capacités et les limites du modèle, notamment en matière de précision des diagnostics et de consommation des ressources matérielles.

La comparaison avec ChatGPT a permis d'observer les différences entre une solution locale et une solution accessible en ligne.

**Projet réalisé dans le cadre d'un travail académique.**
