# Intégration Continue avec Jenkins - Formation

**Job Jenkins :** Formation_Integration_Continue
**Type de job :** Projet Maven
**Dépôt Git :** https://github.com/jenkins-docs/simple-java-maven-app.git
**Branche :** main
**POM Racine :** pom.xml
**Goals Maven :** clean install
**Date :** 20/12/2026

---

## 1. Captures demandées

### 1.1 Tableau de bord Jenkins

![Tableau de bord Jenkins](https://raw.githubusercontent.com/Illiassou05/devops-s1-illiassou-seybou-hamadou/main/preuves/Jenkins/01-tableau-de-bord.png)

> Sur le tableau de bord, on voit le job `Formation_Integration_Continue` avec un dernier succès en vert `#4`.

### 1.2 Configuration des outils (Gérer Jenkins > Tools)

![Configuration JDK](../preuves/Jenkins/02a-configuration-outils-JDK.png)
![Configuration Git](../preuves/Jenkins/02b-configuration-outil-Git.png)
![Configuration Maven](../preuves/Jenkins/02c-configuration-outil-maven.png)

> Configuration du JDK, de Git et de Maven dans `Gérer Jenkins > Tools`. Aucun mot de passe n'est visible sur ces captures.

### 1.3 Historique des builds

![Historique des builds](../preuves/Jenkins/03-historique-builds.png)

> Historique des builds : le build #4 est en succès (vert). Cela montre que le build fonctionne.

### 1.4 Extrait de console du build réussi

![Sortie console debut](../preuves/Jenkins/04-console-succes-debut.png)
![Sortie console fin](../preuves/Jenkins/04-console-succes-fin.png)

> [INFO] CONSTRUCTION RÉUSSIE
> [INFO] Temps total : 53,726 s
[INFO] CONSTRUCTION RÉUSSIE
[INFO] Temps total : 53,726 s
[INFO] Terminé le : 2026-12-20T03:33:58+01:00
[JENKINS] Archivage de ...\my-app-1.0-SNAPSHOT.jar
Terminé : SUCCÈS


**Branche construite :** main
**Commit / Revision :** voir la ligne `Checking out Revision ...` dans la sortie console complète du build #4
**Résultat :** SUCCÈS - Fichier généré : `my-app-1.0-SNAPSHOT.jar`

---

## 2. Analyse d'un build en échec

### Erreur rencontrée
ERROR: Non-resolvable parent POM for org.eclipse.cdt:org.eclipse.cdt.core.win32.x86_64:11.6.1.202407022008
Could not find artifact org.eclipse.cdt:cdt-parent:pom:11.7.0-SNAPSHOT

### Cause

Le champ `POM Racine` dans la configuration du job pointait vers un fichier à l'intérieur de Eclipse STS :
C:\Users\HP\Desktop\sts-4.27.0.RELEASE\plugins\org.eclipse.cdt.core.win32.x86_64_...\pom.xml

Jenkins essayait donc de compiler le plugin Eclipse CDT lui-même, et non notre projet. De plus, la `Gestion de code source` était sur `Aucune`, donc Jenkins n'avait aucun vrai projet à compiler.

### Correction

1. Effacer le long chemin dans `POM Racine` et mettre simplement : `pom.xml`
2. Dans `Gestion de code source`, cocher `Git`
3. Mettre l'URL : `https://github.com/jenkins-docs/simple-java-maven-app.git`
4. Garder la branche `*/main`
5. Garder les Goals : `clean install`
6. Sauvegarder et relancer un build

### Résultat

Build #4 : `BUILD SUCCESS` - Le problème est réglé.

---

## 3. Différence entre déclenchement temporisé et polling SCM

Le déclenchement temporisé, aussi appelé `Build periodically`, lance le build à une heure fixe grâce à une expression cron, par exemple tous les jours à 8h, même s'il n'y a eu aucun changement dans le code.

Le polling SCM, aussi appelé `Poll SCM`, demande à Jenkins de vérifier régulièrement le dépôt Git, par exemple toutes les 5 minutes, et il ne lance le build que s'il détecte un nouveau commit.

En résumé : le temporisé lance à heure fixe, le polling lance seulement si le code a changé.

---

## 4. Conclusion : L'intérêt du feedback rapide en Intégration Continue

Le feedback rapide est le cœur de l'Intégration Continue. Quand un développeur pousse son code, il sait en quelques minutes si son build est réussi ou en échec, au lieu de découvrir le problème plusieurs jours plus tard. Cela permet de corriger l'erreur tout de suite, quand le changement est encore frais dans sa tête. Cela évite aussi d'accumuler des erreurs et de bloquer toute l'équipe. Grâce à ce retour rapide, la qualité du code reste stable et les livraisons sont plus fiables. En conclusion, plus le feedback est rapide, moins la correction coûte cher et plus l'équipe travaille sereinement.

---

## 5. Questions de validation

### 1. Quel est le rôle de JENKINS_HOME ?

C'est le dossier principal où Jenkins stocke tout : sa configuration, les jobs, l'historique des builds, les workspaces, les plugins, les logs et les credentials. Sur notre PC, c'est `C:\Users\HP\Jenkins_Home`. Si on perd ce dossier, on perd tout Jenkins.

### 2. Pourquoi faut-il vérifier la compatibilité entre Jenkins et Java ?

Parce que chaque version de Jenkins exige une version précise de Java pour fonctionner. Si on utilise une version trop ancienne ou trop récente, Jenkins peut ne pas démarrer ou planter. Il faut donc vérifier la version demandée avant l'installation.

### 3. Quelle différence entre la version Java qui exécute Jenkins et celle utilisée pour compiler un projet ?

La version Java qui exécute Jenkins, c'est le Java qui fait tourner le serveur Jenkins lui-même. La version Java pour compiler, c'est le JDK qu'on choisit dans `Gérer Jenkins > Tools` pour compiler un projet précis. On peut donc faire tourner Jenkins avec Java 17 et compiler un projet avec Java 11 ou Java 21, c'est indépendant.

### 4. Pourquoi les credentials ne doivent-ils pas être écrits directement dans le job ou dans le code source ?

Parce que si on les met en clair dans le code ou dans le job, ils peuvent être vus par tout le monde, copiés, et publiés par erreur sur GitHub. Un mot de passe volé permet d'accéder au dépôt ou au serveur. Il faut utiliser le gestionnaire de credentials de Jenkins, qui les stocke chiffrés et les masque dans les logs.

### 5. Quel est le rôle du plugin Maven Integration ?

Il permet à Jenkins de comprendre les projets Maven. Il ajoute le type de job `Projet Maven`, il sait lire le `pom.xml`, lancer les goals comme `clean install`, et afficher les résultats des tests et des modules. Sans lui, Jenkins ne sait pas gérer un projet Maven automatiquement.

### 6. Quelle information permet de relier un build Jenkins à une version précise du dépôt Git ?

C'est l'identifiant du commit, aussi appelé `Revision` ou hash SHA du commit, avec la branche, par exemple `main`. Dans la console, on voit la ligne `Checking out Revision <hash>`. Ce hash prouve exactement quelle version du code a été construite.

### 7. Quelle différence entre un build planifié et un build déclenché après la détection d'un commit ?

Un build planifié se lance à une heure fixe, avec une expression cron, même sans changement. Un build déclenché après détection d'un commit se lance seulement quand Jenkins détecte un nouveau push, grâce au polling SCM ou au webhook. Le premier est basé sur le temps, le second est basé sur un événement.

### 8. Quelles informations faut-il consulter en priorité lorsqu'un build échoue ?

Il faut consulter en priorité : 1) La sortie console, 2) L'étape exacte où ça a planté, par exemple `Parsing POMs`, `Compilation` ou `Tests`, 3) Le message d'erreur, 4) La branche et le commit construit, 5) Le dernier changement de code. Dans notre cas, la console a montré `Non-resolvable parent POM`, ce qui nous a permis de voir que le POM Racine pointait vers STS et pas vers notre projet.

