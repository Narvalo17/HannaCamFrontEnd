# 🌸 HannaCam - Site Web de Beauté

Bienvenue dans le projet HannaCam ! Ce guide vous explique **étape par étape** comment installer, configurer et déployer le site web, même si vous n'êtes pas développeur.

---

## 📋 Table des matières

1. [Qu'est-ce que ce projet ?](#quest-ce-que-ce-projet-)
2. [Ce dont vous avez besoin](#ce-dont-vous-avez-besoin)
3. [Installation étape par étape](#installation-étape-par-étape)
4. [Configuration des services](#configuration-des-services)
5. [Démarrage de l'application](#démarrage-de-lapplication)
6. [Sécurité et protection des données](#sécurité-et-protection-des-données)
7. [Déploiement en production](#déploiement-en-production)
   - 📖 **Guide complet** : Voir [DEPLOIEMENT.md](DEPLOIEMENT.md)
   - ⚡ **Guide rapide** : Voir [DEPLOIEMENT_RAPIDE.md](DEPLOIEMENT_RAPIDE.md)
8. [Résolution de problèmes](#résolution-de-problèmes)
9. [Support et aide](#support-et-aide)

---

## 🎯 Qu'est-ce que ce projet ?

HannaCam est un site web complet pour un salon de beauté qui permet :
- ✅ Afficher les prestations et services
- ✅ Prendre des rendez-vous en ligne
- ✅ Payer un acompte via Stripe (paiement sécurisé)
- ✅ Envoyer des messages de contact
- ✅ Recevoir des notifications par email

Le projet est composé de **deux parties** :
1. **Frontend** : Le site web visible par les clients (fichiers HTML, CSS, JavaScript)
2. **Backend** : Le serveur qui gère les données et les paiements (Java Spring Boot)

---

## 🛠️ Ce dont vous avez besoin

Avant de commencer, assurez-vous d'avoir :

### Logiciels nécessaires

1. **Java 17 ou plus récent**
   - Téléchargez depuis : https://www.oracle.com/java/technologies/downloads/
   - Vérifiez l'installation : Ouvrez un terminal et tapez `java -version`

2. **Maven** (gestionnaire de dépendances Java)
   - Téléchargez depuis : https://maven.apache.org/download.cgi
   - Vérifiez l'installation : Tapez `mvn -version` dans un terminal

3. **Un éditeur de texte** (optionnel mais recommandé)
   - Visual Studio Code : https://code.visualstudio.com/
   - Ou tout autre éditeur de votre choix

4. **Un navigateur web**
   - Chrome, Firefox, Edge, Safari (n'importe lequel)

### Comptes et services nécessaires

1. **Compte Gmail** (pour envoyer des emails)
2. **Compte Stripe** (pour les paiements) - Gratuit pour les tests
3. **Compte d'hébergement** (pour mettre le site en ligne) - Optionnel pour le moment

---

## 📦 Installation étape par étape

### Étape 1 : Télécharger le projet

1. Si vous avez le projet sur votre ordinateur, ouvrez le dossier dans votre explorateur de fichiers
2. Notez l'emplacement du dossier (par exemple : `C:\Users\VotreNom\Desktop\HannaCam`)

### Étape 2 : Vérifier Java et Maven

1. Ouvrez un terminal (Invite de commandes sur Windows, Terminal sur Mac/Linux)
2. Tapez `java -version` et appuyez sur Entrée
   - Vous devriez voir quelque chose comme "java version 17.0.x"
3. Tapez `mvn -version` et appuyez sur Entrée
   - Vous devriez voir des informations sur Maven

**❌ Si ces commandes ne fonctionnent pas :**
- Installez Java et Maven (voir liens ci-dessus)
- Redémarrez votre ordinateur après l'installation
- Réessayez les commandes

### Étape 3 : Configurer les variables d'environnement

Les **variables d'environnement** sont des informations sensibles (mots de passe, clés API) que vous ne devez **jamais** partager publiquement.

#### Sur Windows :

1. Ouvrez le menu Démarrer
2. Recherchez "Variables d'environnement"
3. Cliquez sur "Modifier les variables d'environnement système"
4. Cliquez sur "Variables d'environnement"
5. Dans "Variables système", cliquez sur "Nouveau"
6. Ajoutez chaque variable une par une :

**Variable 1 : Email**
- Nom : `EMAIL_PASSWORD`
- Valeur : Votre mot de passe d'application Gmail (voir section Configuration)

**Variable 2 : Stripe Secret Key**
- Nom : `STRIPE_SECRET_KEY`
- Valeur : Votre clé secrète Stripe (commence par `sk_test_`)

**Variable 3 : Stripe Publishable Key**
- Nom : `STRIPE_PUBLISHABLE_KEY`
- Valeur : Votre clé publique Stripe (commence par `pk_test_`)

**Variable 4 : Frontend URL**
- Nom : `APP_FRONTEND_URL`
- Valeur : `http://localhost:5500` (pour le développement)

#### Sur Mac/Linux :

1. Ouvrez un terminal
2. Éditez le fichier `~/.bashrc` ou `~/.zshrc` :
   ```bash
   nano ~/.bashrc
   ```
3. Ajoutez ces lignes à la fin du fichier :
   ```bash
   export EMAIL_PASSWORD="votre_mot_de_passe"
   export STRIPE_SECRET_KEY="sk_test_votre_cle"
   export STRIPE_PUBLISHABLE_KEY="pk_test_votre_cle"
   export APP_FRONTEND_URL="http://localhost:5500"
   ```
4. Sauvegardez (Ctrl+X, puis Y, puis Entrée)
5. Rechargez : `source ~/.bashrc`

---

## ⚙️ Configuration des services

### 1. Configuration Gmail (pour les emails)

Pour que l'application puisse envoyer des emails, vous devez créer un **"Mot de passe d'application"** :

1. Allez sur https://myaccount.google.com/
2. Cliquez sur "Sécurité" dans le menu de gauche
3. Activez la "Validation en deux étapes" si ce n'est pas déjà fait
4. Allez sur https://myaccount.google.com/apppasswords
5. Sélectionnez :
   - Application : "Mail"
   - Appareil : "Autre (nom personnalisé)"
   - Nom : "HannaCam"
6. Cliquez sur "Générer"
7. **Copiez le mot de passe de 16 caractères** (sans espaces)
8. Utilisez ce mot de passe dans la variable d'environnement `EMAIL_PASSWORD`

**⚠️ Important** : Ce mot de passe est différent de votre mot de passe Gmail normal !

### 2. Configuration Stripe (pour les paiements)

Stripe est le service qui gère les paiements en ligne de manière sécurisée.

#### Créer un compte Stripe :

1. Allez sur https://stripe.com
2. Cliquez sur "Créer un compte"
3. Remplissez le formulaire (c'est gratuit)
4. Vérifiez votre email

#### Obtenir les clés API :

1. Une fois connecté, allez dans le **Dashboard Stripe**
2. Cliquez sur "Développeurs" dans le menu de gauche
3. Cliquez sur "Clés API"
4. Vous verrez deux clés :

   **Clé secrète** (commence par `sk_test_` pour les tests) :
   - C'est la clé que vous mettez dans `STRIPE_SECRET_KEY`
   - ⚠️ **NE PARTAGEZ JAMAIS CETTE CLÉ !**

   **Clé publiable** (commence par `pk_test_` pour les tests) :
   - C'est la clé que vous mettez dans `STRIPE_PUBLISHABLE_KEY`
   - Cette clé peut être utilisée dans le code frontend

5. Copiez ces deux clés et ajoutez-les comme variables d'environnement

**📝 Note** : Les clés qui commencent par `sk_test_` et `pk_test_` sont pour les **tests** (pas de vrais paiements). Pour la production, vous utiliserez des clés qui commencent par `sk_live_` et `pk_live_`.

### 3. Configuration de la base de données

Par défaut, l'application utilise **H2**, une base de données en mémoire (les données sont perdues quand vous arrêtez l'application). C'est parfait pour tester.

Pour la **production**, vous devrez utiliser **MySQL** :
1. Installez MySQL sur votre serveur
2. Créez une base de données nommée `hannaCam`
3. Modifiez le fichier `application.properties` (voir section suivante)

---

## 🚀 Démarrage de l'application

### Étape 1 : Ouvrir un terminal

1. Ouvrez un terminal (Invite de commandes)
2. Naviguez vers le dossier du projet :
   ```bash
   cd C:\Users\VotreNom\Desktop\HannaCam\BackEnd
   ```
   (Remplacez le chemin par votre chemin réel)

### Étape 2 : Compiler le projet

Tapez cette commande et attendez qu'elle se termine :
```bash
mvn clean install
```

Cette commande peut prendre quelques minutes la première fois (elle télécharge les dépendances).

**✅ Si tout va bien**, vous verrez "BUILD SUCCESS" à la fin.

**❌ Si vous avez une erreur**, vérifiez :
- Que Java est bien installé (`java -version`)
- Que Maven est bien installé (`mvn -version`)
- Que vous êtes dans le bon dossier (`BackEnd`)

### Étape 3 : Démarrer le serveur backend

Tapez cette commande :
```bash
mvn spring-boot:run
```

**✅ Si tout va bien**, vous verrez :
```
Started HannaCamApplication in X.XXX seconds
```

Le serveur backend est maintenant en cours d'exécution sur **http://localhost:8080**

**⚠️ Important** : Laissez ce terminal ouvert ! Si vous le fermez, le serveur s'arrêtera.

### Étape 4 : Ouvrir le site web (Frontend)

1. Ouvrez un **nouveau terminal** (ne fermez pas celui du backend)
2. Naviguez vers le dossier racine du projet :
   ```bash
   cd C:\Users\VotreNom\Desktop\HannaCam
   ```
3. Si vous avez Python installé, vous pouvez démarrer un serveur simple :
   ```bash
   python -m http.server 5500
   ```
   
   Ou utilisez n'importe quel serveur web local (Live Server dans VS Code, etc.)

4. Ouvrez votre navigateur et allez sur : **http://localhost:5500**

**🎉 Félicitations !** Votre site est maintenant en ligne localement !

---

## 🔒 Sécurité et protection des données

### Pourquoi la sécurité est importante

Votre application contient des informations **sensibles** :
- Mots de passe
- Clés API Stripe (qui permettent de gérer les paiements)
- Données personnelles des clients

Si ces informations tombent entre de mauvaises mains, cela peut causer :
- Des pertes financières
- Des violations de données personnelles
- Des problèmes légaux

### Ce qui a été mis en place

✅ **Spring Security** : Protège les endpoints sensibles
- Les endpoints publics (création de contact, paiement) sont accessibles
- Les endpoints sensibles (suppression de données) sont protégés

✅ **Variables d'environnement** : Les informations sensibles ne sont plus dans le code
- Les clés Stripe sont dans des variables d'environnement
- Le mot de passe email est dans une variable d'environnement
- Ces variables ne sont **jamais** partagées publiquement

✅ **Fichier .gitignore** : Empêche de partager accidentellement des fichiers sensibles
- Le fichier `application.properties` avec les vraies valeurs n'est pas dans Git
- Les fichiers `.env` ne sont pas dans Git

### Ce que VOUS devez faire

1. **Ne partagez JAMAIS** :
   - Les clés Stripe (surtout les clés secrètes)
   - Les mots de passe
   - Le fichier `application.properties` avec les vraies valeurs

2. **Utilisez TOUJOURS** des variables d'environnement en production :
   - Ne mettez jamais de vraies clés directement dans le code
   - Configurez les variables d'environnement sur votre plateforme d'hébergement

3. **Vérifiez régulièrement** :
   - Que vos clés Stripe n'ont pas été compromises
   - Que personne n'a accès à votre compte Stripe sans autorisation

---

## 🌐 Déploiement en production

Quand vous êtes prêt à mettre le site en ligne pour de vrai, consultez les guides détaillés :

- 📖 **[Guide complet de déploiement](DEPLOIEMENT.md)** : Instructions détaillées pour toutes les plateformes
- ⚡ **[Guide rapide](DEPLOIEMENT_RAPIDE.md)** : Déploiement en 5 minutes avec Railway + Netlify

### Résumé rapide :

### Choisir une plateforme d'hébergement

Options populaires :
- **Heroku** : Facile à utiliser, gratuit pour commencer
- **AWS** : Plus complexe mais très puissant
- **DigitalOcean** : Bon compromis entre simplicité et puissance
- **Vercel/Netlify** : Pour le frontend (gratuit)

### Étapes de déploiement

1. **Préparer le backend** :
   - Compilez le projet : `mvn clean package`
   - Vous obtiendrez un fichier `.jar` dans le dossier `target`

2. **Configurer les variables d'environnement** :
   - Sur votre plateforme d'hébergement, configurez toutes les variables d'environnement
   - Utilisez les clés Stripe **LIVE** (pas les clés de test)
   - Configurez l'URL de votre site dans `APP_FRONTEND_URL`

3. **Déployer le backend** :
   - Suivez les instructions de votre plateforme d'hébergement
   - Assurez-vous que le port est configuré correctement

4. **Déployer le frontend** :
   - Uploadez tous les fichiers HTML, CSS, JavaScript
   - Modifiez `script.js` pour pointer vers l'URL de votre backend (pas localhost)

5. **Tester** :
   - Testez tous les fonctionnalités
   - Vérifiez que les paiements fonctionnent
   - Vérifiez que les emails sont envoyés

### Passer en mode production Stripe

1. Dans votre Dashboard Stripe, passez en mode "Live"
2. Obtenez vos nouvelles clés (qui commencent par `sk_live_` et `pk_live_`)
3. Remplacez les clés de test par les clés live dans vos variables d'environnement
4. Testez avec un petit montant d'abord !

---

## 🐛 Résolution de problèmes

### Le serveur ne démarre pas

**Erreur : "Port 8080 already in use"**
- Solution : Un autre programme utilise le port 8080
- Changez le port dans `application.properties` : `server.port=8081`

**Erreur : "Cannot find Java"**
- Solution : Java n'est pas installé ou pas dans le PATH
- Réinstallez Java et redémarrez votre ordinateur

**Erreur : "Maven not found"**
- Solution : Maven n'est pas installé ou pas dans le PATH
- Réinstallez Maven et redémarrez votre ordinateur

### Les emails ne sont pas envoyés

**Vérifiez** :
1. Que vous avez bien créé un "Mot de passe d'application" Gmail
2. Que la variable d'environnement `EMAIL_PASSWORD` est bien configurée
3. Que la validation en deux étapes est activée sur Gmail

### Les paiements Stripe ne fonctionnent pas

**Vérifiez** :
1. Que vos clés Stripe sont correctes dans les variables d'environnement
2. Que vous utilisez les clés de **test** en développement
3. Que l'URL de retour (`APP_FRONTEND_URL`) est correcte
4. Dans le Dashboard Stripe, vérifiez les logs d'erreur

### Le frontend ne peut pas communiquer avec le backend

**Vérifiez** :
1. Que le backend est bien démarré (terminal ouvert)
2. Que le backend écoute sur le port 8080
3. Que l'URL dans `script.js` est correcte
4. Ouvrez la console du navigateur (F12) pour voir les erreurs

---

## 📚 Support et aide

### Documentation supplémentaire

- **Démarrer le backend** : Voir `DEMARRER_BACKEND.md`
- **Configuration Stripe** : Voir `STRIPE_SETUP.md` et `CONFIGURATION_STRIPE.md`
- **Exemple de configuration** : Voir `BackEnd/src/main/resources/application.properties.example`

### Ressources utiles

- **Spring Boot** : https://spring.io/projects/spring-boot
- **Stripe Documentation** : https://stripe.com/docs
- **Java Documentation** : https://docs.oracle.com/javase/

### Obtenir de l'aide

Si vous rencontrez un problème :
1. Vérifiez d'abord la section "Résolution de problèmes" ci-dessus
2. Vérifiez les logs d'erreur dans le terminal
3. Vérifiez la console du navigateur (F12) pour les erreurs JavaScript
4. Consultez la documentation des services (Stripe, Gmail, etc.)

---

## ✅ Checklist avant le déploiement

Avant de mettre le site en production, vérifiez que :

- [ ] Toutes les variables d'environnement sont configurées
- [ ] Les clés Stripe LIVE sont configurées (pas les clés de test)
- [ ] Le mot de passe Gmail est un "Mot de passe d'application"
- [ ] Le fichier `application.properties` avec les vraies valeurs n'est pas dans Git
- [ ] Tous les tests fonctionnent localement
- [ ] Les paiements fonctionnent en mode test
- [ ] Les emails sont bien envoyés
- [ ] Le site est accessible et fonctionne correctement
- [ ] Vous avez une sauvegarde de la base de données
- [ ] Vous avez documenté toutes les configurations

---

## 📝 Notes importantes

- **Ne commitez JAMAIS** le fichier `application.properties` avec des vraies valeurs
- **Utilisez TOUJOURS** des variables d'environnement en production
- **Testez TOUJOURS** en mode test avant de passer en production
- **Sauvegardez régulièrement** votre base de données
- **Surveillez** les logs pour détecter les problèmes

---

**🎉 Bonne chance avec votre site HannaCam !**

Si vous avez des questions, n'hésitez pas à consulter la documentation ou à demander de l'aide.

