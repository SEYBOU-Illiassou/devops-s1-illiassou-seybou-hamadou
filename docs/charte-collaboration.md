\# Charte de collaboration



\## 1. Convention de nommage des branches

* main : branche stable, jamais de commit direct
* feature/<nom-court> : nouvelle fonctionnalité. Ex : feature/charte-collaboration
* &#x20; fix/<nom-court> : correction de bug
* &#x20; docs/<nom-court> : documentation





\## 2. Règles de commit

* Un commit = une seule idée, petit et atomique
* Message clair au présent : Ajoute la charte de collaboration
* Pas de commit avec des fichiers inutiles, ni de secrets, ni de mots de passe
* Vérifier avec git status et git diff avant chaque commit



\## 3. Critères de revu

* Le document est relu par un pair avant fusion
* Vérifier : orthographe, structure, pas de données personnelles, pas de secret
* La revue se fait avec git diff main...feature/charte-collaboration





\## 4. Traitement des conflits

1. Ne jamais forcer avec push --force sur main
2. Récupérer les changements : git pull
3. Ouvrir le fichier en conflit, choisir la bonne version, enlever les marqueurs <<<<<
4. Tester, puis git add, git commit, git push





\## 5. Definition of Done

* \[ ] Fichiers présents et lisibles
* \[ ] Historique propre et compréhensible
* \[ ] Revue par un pair faite
* \[ ] Branche fusionnée et vérifiée par clonage
* \[ ] Aucun service ni donnée privée dans le dépôt

