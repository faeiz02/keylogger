# 🐍 Keylogger Éducatif Avancé avec Persistance et Exfiltration par Buffer

Ce projet est un outil d'étude de la cybersécurité et de la programmation système. Il implémente un keylogger basé sur Python avec des mécanismes de résilience avancés typiques des logiciels malveillants réels (pour des raisons éducatives uniquement).

## ⚠️ Avertissement Légal et Éthique

**L'utilisation de ce code pour surveiller des systèmes informatiques sans le consentement explicite et écrit de l'utilisateur ou du propriétaire du système est STRICTEMENT INTERDITE et peut être ILLÉGALE.**

Ce projet est conçu **UNIQUEMENT** à des fins éducatives, de recherche en sécurité, et de tests sur des systèmes dont vous êtes le propriétaire légal. L'auteur décline toute responsabilité en cas d'utilisation abusive.

## 🌟 Fonctionnalités Clés

* **Exfiltration par Buffer :** Les frappes sont accumulées dans un buffer en mémoire (`keystrokes_buffer`).
* **Tentative d'Envoi à Chaque Frappe :** Une tentative d'exfiltration est faite vers le serveur C2 (Command & Control) simulé à **chaque** nouvelle frappe.
* **Persistance Hors Ligne :** En cas d'échec de l'exfiltration, les logs en mémoire sont immédiatement sauvegardés dans un fichier local (`log_frappes_offline.txt`).
* **Récupération Intégrale :** Lors de l'envoi réussi, le script envoie le contenu du buffer en mémoire **PLUS** l'intégralité du fichier de logs local.
* **Nettoyage Automatique :** En cas de succès, le buffer en mémoire et le fichier local sont intégralement vidés.
* **Serveur C2 Simulé :** Un script Flask simple (`keyloger_server.py`) est fourni pour simuler le point de réception des logs.
