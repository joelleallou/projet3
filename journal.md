# Journal de bord — Projet 3 : Explorer et évaluer une technologie d'IA

**Membres de l'équipe :** Laeticia et Joelle  
**Dépôt GitHub :** https://github.com/joelleallou/projet3  
**Technologie étudiée :** Ollama avec Llama 3.2:3B  
**Modèle complémentaire :** Qwen3:4B  
**Solution de comparaison :** ChatGPT

---

## 1. Objectif du journal

Ce journal permet de conserver une trace des activités réalisées pendant le projet.

Il présente :
- Les recherches effectuées dans le cadre de la veille technologique.
- Les décisions concernant les technologies utilisées.
- Les changements apportés au choix du modèle.
- Les installations et les configurations réalisées.
- Les tests effectués avec les modèles IA.
- Les problèmes rencontrés et les solutions essayées.
- Les résultats obtenus.
- Les contributions des membres de l'équipe.

## 2. Historique des activités

### 7 novembre 2026 — Recherche et proposition du projet

**Activités réalisées :**

- Définition du besoin informatique.
- Identification du problème à résoudre : aider un technicien à diagnostiquer des problèmes réseau.
- Définition des utilisateurs cibles : techniciens informatiques et administrateurs réseau.
- Recherche de technologies d'intelligence artificielle pouvant fonctionner localement.
- Consultation de la documentation officielle d'Ollama.
- Consultation du dépôt officiel de Qwen3 sur GitHub.
- Consultation de la bibliothèque de modèles Ollama.
- Préparation de la proposition du projet.

**Sources consultées :**

| Source | Information recherchée |
|---|---|
| [Documentation Ollama](https://docs.ollama.com/) | Installation et utilisation d'Ollama |
| [GitHub Qwen3](https://github.com/QwenLM/Qwen3) | Caractéristiques et possibilités de Qwen3 |
| [Bibliothèque Ollama](https://ollama.com/library) | Disponibilité des modèles IA |

**Choix initial :**

Au début du projet, notre choix technologique s'orientait vers Qwen3:4B comme modèle principal pour développer notre assistant IA de diagnostic réseau.

**Résultat :**

La proposition du projet a été préparée pour validation par l'enseignant.

### Après la validation de l'enseignant — Changement du modèle principal

**Situation initiale :**

Notre proposition initiale reposait sur l'utilisation de Qwen3:4B comme modèle principal.

**Décision prise :**

Après présentation de notre proposition, l'enseignant a validé l'utilisation de Llama 3.2:3B comme modèle principal du projet.

Nous avons donc modifié notre choix technologique afin de respecter la validation de l'enseignant.

**Modifications apportées :**

- Abandon de Qwen3:4B comme modèle principal.
- Adoption de Llama 3.2:3B comme modèle principal.
- Installation et configuration de Llama avec Ollama.
- Connexion de Llama à Cherry Studio.
- Réalisation des trois scénarios de diagnostic avec Llama.
- Conservation de Qwen3:4B pour des expérimentations complémentaires.

**Résultat :**

Le projet a été réorienté vers Llama 3.2:3B, qui constitue désormais la technologie principale étudiée.

Qwen3:4B reste utilisé comme modèle supplémentaire pour observer les différences de fonctionnement et de performances.

### 2 décembre 2026 — Installation et configuration de l'environnement

**Activités réalisées :**

- Installation et lancement d'Ollama sous Windows.
- Vérification de l'installation avec PowerShell.
- Installation et ouverture de Cherry Studio.
- Configuration du fournisseur Ollama dans Cherry Studio.
- Vérification de l'adresse API locale.
- Synchronisation des modèles disponibles.

**Commandes utilisées :**

```powershell
ollama --version
ollama list
```

**Résultats obtenus :**

Ollama a été lancé correctement dans PowerShell.

La version observée était `0.40.18`.

Cherry Studio a été configuré avec l'adresse :

```text
http://localhost:11434
```

**Difficultés :**

La configuration initiale nécessitait de vérifier la communication entre Cherry Studio et Ollama.

**Résultat :**

L'environnement de travail a été préparé pour les expérimentations.

### 2 décembre 2026 — Installation et validation de Llama 3.2:3B

**Activités réalisées :**

- Installation et vérification de Llama 3.2:3B.
- Vérification de ses caractéristiques avec la commande `ollama show`.
- Vérification du modèle actif avec `ollama ps`.
- Analyse de la quantification et de la longueur du contexte.
- Sélection de Llama dans Cherry Studio.

**Commande utilisée :**

```powershell
ollama show llama3.2:3b
```

**Caractéristiques observées :**

| Paramètre | Valeur |
|---|---|
| Architecture | Llama |
| Paramètres | 3,2 milliards |
| Quantification | Q4_K_M |
| Longueur du contexte | 131072 tokens |
| Embedding length | 3072 |

**Résultat :**

Llama 3.2:3B a été installé et configuré correctement. Il est devenu le modèle principal utilisé pour les expérimentations.

### 2 décembre 2026 — Réalisation du test DNS

**Objectif :**

Vérifier la capacité de Llama à identifier un problème de résolution DNS.

**Configuration fournie :**

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.1.25 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.1.1 |
| Serveur DNS | 192.168.1.250 |

**Activités réalisées :**

- Envoi du scénario à Llama dans Cherry Studio.
- Analyse de la réponse.
- Vérification des commandes proposées.
- Comparaison avec le résultat attendu.

**Résultat obtenu :**

Llama a identifié le DNS comme une cause possible et a proposé plusieurs commandes, notamment `ipconfig /all`, `nslookup` et `ping`.

Cependant, il n'a pas suffisamment précisé comment tester directement le serveur DNS configuré.

**Conclusion :**

Test partiellement réussi.

### 2 décembre 2026 — Réalisation du test avec informations insuffisantes

**Objectif :**

Vérifier si Llama est capable de demander des renseignements supplémentaires avant de proposer une solution.

**Situation présentée :**

Un utilisateur indique qu'il ne peut pas accéder à Internet sans fournir sa configuration réseau.

**Activités réalisées :**

- Envoi du scénario à Llama.
- Analyse des questions posées par le modèle.
- Évaluation de la pertinence des informations demandées.

**Résultat obtenu :**

Llama a posé plusieurs questions pour obtenir des renseignements supplémentaires.

Cependant, certaines questions étaient peu pertinentes. Il a également suggéré une réinitialisation du réseau avant les vérifications de base et demandé les identifiants du routeur.

**Conclusion :**

Test partiellement réussi.

Une demande de mot de passe n'est pas appropriée dans un diagnostic de ce type.

### 2 décembre 2026 — Réalisation du test de configuration IP

**Objectif :**

Vérifier la capacité de Llama à identifier une erreur dans une configuration réseau.

**Configuration fournie :**

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.1.25 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.2.1 |
| DNS | 8.8.8.8 |

**Résultat attendu :**

L'adresse IP et la passerelle doivent normalement appartenir au même sous-réseau pour une communication directe.

**Résultat obtenu :**

Llama a proposé des commandes de vérification, mais n'a pas identifié l'incohérence entre l'adresse IP et la passerelle.

**Conclusion :**

Test échoué.

Le modèle a rencontré des difficultés dans l'analyse de cette configuration IP.

### 2 décembre 2026 — Comparaison avec ChatGPT

**Activités réalisées :**

- Soumission des mêmes scénarios à ChatGPT.
- Analyse des réponses.
- Comparaison de la pertinence des diagnostics.
- Comparaison des commandes proposées.
- Évaluation de la gestion des renseignements manquants.

**Résultats :**

ChatGPT a fourni des réponses plus détaillées dans les trois scénarios.

Il a notamment :
- Mieux expliqué les vérifications DNS.
- Posé des questions plus pertinentes lorsque les informations étaient insuffisantes.
- Identifié l'erreur de passerelle dans le troisième scénario.

**Conclusion :**

Dans les essais réalisés, ChatGPT a obtenu de meilleurs résultats en matière de précision et de qualité des explications.

### 2 décembre 2026 — Mesure des ressources matérielles

**Objectif :**

Observer les ressources utilisées par l'exécution locale du modèle.

**Activités réalisées :**

- Consultation du Gestionnaire des tâches Windows.
- Mesure de la mémoire vive totale.
- Mesure de la mémoire disponible.
- Observation de la consommation du groupe Ollama.
- Vérification du processeur utilisé par le modèle.

**Résultats obtenus :**

| Indicateur | Résultat |
|---|---:|
| RAM totale | 15,78 Go |
| RAM disponible | 5,44 Go |
| Mémoire du groupe Ollama | 6 526,7 Mo |
| CPU observé dans le Gestionnaire des tâches | 44,5 % |
| Exécution indiquée par `ollama ps` | 100 % CPU |

**Conclusion :**

L'exécution locale mobilise une quantité importante de ressources matérielles.

Le modèle fonctionne principalement sur le processeur dans l'environnement testé.

### 2 décembre 2026 — Mesure du temps de réponse de Llama

**Objectif :**

Évaluer le temps nécessaire à Llama pour répondre à une question technique.

**Méthode :**

La même question portant sur les différences entre une adresse IP, un masque de sous-réseau, une passerelle et un serveur DNS a été envoyée trois fois.

**Résultat obtenu :**

Chaque réponse a nécessité environ 5 à 6 minutes.

Le temps total estimé pour les trois essais est donc de 15 à 18 minutes.

**Conclusion :**

Le temps de réponse est élevé pour une utilisation interactive dans un contexte de dépannage informatique.

### 2 décembre 2026 — Optimisation des paramètres de Llama

**Problème identifié :**

La fenêtre de contexte initiale était configurée à 131072 tokens.

Nous avons souhaité essayer une configuration plus légère.

**Modifications réalisées dans Cherry Studio :**

| Paramètre | Avant | Après |
|---|---:|---:|
| Context window | 131072 | 4096 |
| Max output tokens | Non renseigné | 2048 |
| Max input tokens | Non renseigné | Non renseigné |

**Objectif :**

Réduire les besoins en ressources et observer une éventuelle amélioration du temps de réponse.

**Résultat :**

La configuration a été modifiée. Une nouvelle mesure comparative doit être réalisée pour confirmer l'effet de l'optimisation.

### 2 décembre 2026 — Retour à Qwen3:4B pour une expérimentation complémentaire

**Objectif :**

Après avoir utilisé Llama comme modèle principal, nous avons décidé de revenir à Qwen3:4B pour effectuer des essais supplémentaires.

Cette expérimentation permet de compléter notre étude et d'observer le comportement d'un deuxième modèle local.

**Activités réalisées :**

- Installation de Qwen3:4B avec Ollama.
- Synchronisation du modèle dans Cherry Studio.
- Configuration d'une fenêtre de contexte de 4096 tokens.
- Configuration d'une limite de sortie de 2048 tokens.
- Envoi d'une question simple portant sur les adresses IPv4.

**Résultat préliminaire :**

Qwen a généré une réponse expliquant le fonctionnement d'une adresse IP et donnant un exemple d'adresse IPv4.

La réponse a été jugée trop longue pour une utilisation rapide.

**Difficulté rencontrée :**

Un message d'erreur de type `Out of Memory` est apparu lors d'une tentative de démarrage de Qwen.

Le serveur n'arrivait pas à allouer suffisamment de mémoire pour initialiser le contexte du modèle.

**Actions réalisées :**

- Arrêt du modèle Llama.
- Vérification des modèles actifs avec `ollama ps`.
- Vérification du chargement de Qwen.
- Réduction des paramètres de contexte pour limiter les besoins en mémoire.

**Résultat obtenu :**

Qwen3:4B a ensuite été affiché comme modèle chargé dans Ollama avec un contexte de 4096 tokens et une exécution sur CPU.

**Conclusion :**

Qwen a pu être lancé après les ajustements. Cependant, les besoins en mémoire et la longueur des réponses représentent des éléments à prendre en compte.

Cette expérimentation reste complémentaire à l'étude principale de Llama 3.2:3B.

---

## 3. Synthèse des difficultés rencontrées

| Difficulté | Action réalisée ou envisagée |
|---|---|
| Temps de réponse élevé de Llama | Réduction de la fenêtre de contexte à 4096 tokens |
| Consommation importante de RAM | Observation avec le Gestionnaire des tâches |
| Erreur de mémoire avec Qwen | Arrêt de Llama et vérification du chargement de Qwen |
| Réponses trop longues de Qwen | Réduction envisagée de la limite de sortie à 512 tokens |
| Diagnostic incomplet de Llama | Comparaison avec ChatGPT et analyse des réponses |

## 4. Veille technologique et suivi des sources

Les sources officielles suivantes ont été retenues pour suivre les évolutions des technologies utilisées.

| Source | Information suivie | Utilité pour le projet |
|---|---|---|
| [Documentation Ollama](https://docs.ollama.com/) | Installation, commandes et gestion des modèles | Faciliter l'administration d'Ollama |
| [Bibliothèque Llama 3.2](https://ollama.com/library/llama3.2) | Disponibilité et variantes de Llama | Vérifier le modèle principal |
| [Site officiel Llama](https://www.llama.com/) | Informations sur la famille Llama | Comprendre la technologie étudiée |
| [GitHub Qwen3](https://github.com/QwenLM/Qwen3) | Évolutions et caractéristiques de Qwen | Suivre le modèle complémentaire |

Les sources officielles permettent de vérifier les informations techniques directement auprès des organismes responsables.

Le suivi des dépôts et de la documentation permettra de repérer les changements de versions, les améliorations et les problèmes de compatibilité.

## 5. Contributions des membres

| Membre | Contributions |
|---|---|
| Laeticia | Participation à la préparation du projet, aux installations, aux expérimentations, à l'analyse et à la documentation. |
| Joelle | Installation et configuration d'Ollama, configuration des modèles dans Cherry Studio, réalisation des tests, mesures des ressources et participation à la rédaction. |

Les contributions individuelles doivent être ajustées selon les tâches réellement réalisées par chaque membre.

## 6. Conclusion du journal

Les expérimentations ont permis de mettre en place un assistant d'intelligence artificielle local avec Ollama, Cherry Studio et Llama 3.2:3B.

Le projet a connu une évolution dans le choix technologique. Initialement orienté vers Qwen3:4B, le projet a été réorienté vers Llama 3.2:3B après validation de l'enseignant. Qwen a ensuite été conservé pour des expérimentations complémentaires.

Les tests ont montré que Llama pouvait proposer des pistes de diagnostic, mais qu'il présentait certaines limites dans l'analyse de configurations réseau et dans la pertinence de ses recommandations.

La comparaison avec ChatGPT a permis de constater de meilleures réponses de ce dernier dans les trois scénarios étudiés.

L'expérimentation complémentaire avec Qwen3:4B a également permis d'observer les contraintes de mémoire et de temps de réponse liées à l'exécution locale des modèles.

Le projet nous a permis de mieux comprendre l'installation, la configuration, l'utilisation et l'évaluation d'une technologie d'intelligence artificielle locale.

**Fin du journal de bord.**
