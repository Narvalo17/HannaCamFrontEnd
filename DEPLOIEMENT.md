# 🚀 Guide de Déploiement - HannaCam

Ce guide vous explique **étape par étape** comment déployer votre site HannaCam en ligne.

---

## 📋 Table des matières

1. [Préparation avant déploiement](#préparation-avant-déploiement)
2. [Choisir une plateforme d'hébergement](#choisir-une-plateforme-dhébergement)
3. [Déploiement du Backend](#déploiement-du-backend)
4. [Déploiement du Frontend](#déploiement-du-frontend)
5. [Configuration finale](#configuration-finale)
6. [Tests et vérification](#tests-et-vérification)

---

## ✅ Préparation avant déploiement

### Étape 1 : Vérifier que tout fonctionne localement

Avant de déployer, assurez-vous que :

- [ ] Le backend démarre sans erreur (`mvn spring-boot:run`)
- [ ] Le frontend s'affiche correctement
- [ ] Les paiements Stripe fonctionnent en mode test
- [ ] Les emails sont envoyés correctement
- [ ] Les rendez-vous sont créés dans la base de données

### Étape 2 : Obtenir les clés Stripe LIVE

⚠️ **IMPORTANT** : Pour la production, vous devez utiliser les clés **LIVE** de Stripe (pas les clés de test).

1. Connectez-vous à votre compte Stripe : https://dashboard.stripe.com
2. Cliquez sur le bouton "Activer le mode Live" (en haut à droite)
3. Allez dans **Développeurs > Clés API**
4. Copiez votre **Clé secrète LIVE** (commence par `sk_live_...`)
5. Copiez votre **Clé publiable LIVE** (commence par `pk_live_...`)

⚠️ **ATTENTION** : Les clés LIVE permettent de recevoir de **vrais paiements**. Gardez-les secrètes !

### Étape 3 : Préparer les fichiers

Assurez-vous que :
- [ ] Le fichier `application.properties` avec vos vraies clés n'est **PAS** dans Git
- [ ] Tous les fichiers sensibles sont dans `.gitignore`
- [ ] Vous avez un compte sur la plateforme d'hébergement choisie

---

## 🌐 Choisir une plateforme d'hébergement

### Option 1 : Railway (Recommandé - Facile et gratuit pour commencer)

✅ **Avantages** :
- Gratuit pour commencer (500 heures/mois)
- Très simple à utiliser
- Supporte Java/Spring Boot
- Configuration automatique
- URL gratuite (ex: `votre-app.railway.app`)

🔗 **Site** : https://railway.app

### Option 2 : Render

✅ **Avantages** :
- Gratuit pour commencer
- Facile à configurer
- Supporte Java
- Bonne documentation

🔗 **Site** : https://render.com

### Option 3 : Heroku

✅ **Avantages** :
- Très populaire
- Bonne documentation
- Facile à utiliser

❌ **Inconvénients** :
- Plus cher (gratuit limité)
- Nécessite une carte bancaire

🔗 **Site** : https://heroku.com

### Option 4 : DigitalOcean App Platform

✅ **Avantages** :
- Professionnel
- Bonne performance
- Support excellent

❌ **Inconvénients** :
- Payant (mais pas cher : ~5$/mois)

🔗 **Site** : https://www.digitalocean.com/products/app-platform

---

## 🔧 Déploiement du Backend

### Méthode 1 : Railway (Recommandé)

#### Étape 1 : Créer un compte Railway

1. Allez sur https://railway.app
2. Cliquez sur "Start a New Project"
3. Connectez-vous avec GitHub (recommandé) ou email

#### Étape 2 : Créer un nouveau projet

1. Cliquez sur "New Project"
2. Sélectionnez "Deploy from GitHub repo"
3. Choisissez votre repository HannaCam
4. Railway détectera automatiquement que c'est un projet Java

#### Étape 3 : Configurer les variables d'environnement

1. Dans votre projet Railway, cliquez sur votre service
2. Allez dans l'onglet "Variables"
3. Ajoutez ces variables :

```
STRIPE_SECRET_KEY=sk_live_votre_cle_secrete_live
STRIPE_PUBLISHABLE_KEY=pk_live_votre_cle_publique_live
EMAIL_PASSWORD=votre_mot_de_passe_application_gmail
EMAIL_USERNAME=votre_email@gmail.com
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
APP_FRONTEND_URL=https://votre-site-frontend.com
SERVER_PORT=8080
```

⚠️ **IMPORTANT** : Remplacez toutes les valeurs par vos vraies valeurs !

#### Étape 4 : Configurer le build

Railway détecte automatiquement Maven. Si besoin, créez un fichier `railway.json` à la racine :

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "cd BackEnd && mvn spring-boot:run",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

#### Étape 5 : Déployer

1. Railway va automatiquement détecter votre code
2. Il va compiler et déployer votre application
3. Attendez que le déploiement soit terminé (2-5 minutes)
4. Railway vous donnera une URL (ex: `votre-app.railway.app`)

#### Étape 6 : Configurer la base de données (MySQL)

1. Dans Railway, cliquez sur "New" > "Database" > "MySQL"
2. Railway créera automatiquement une base de données MySQL
3. Railway vous donnera des variables d'environnement pour la connexion
4. Ajoutez ces variables à votre service backend :

```
DB_USERNAME=root
DB_PASSWORD=le_mot_de_passe_généré_par_railway
DB_HOST=le_host_généré_par_railway
DB_PORT=3306
DB_NAME=railway
```

5. Modifiez `application.properties` pour utiliser MySQL (décommentez les lignes MySQL)

---

### Méthode 2 : Render

#### Étape 1 : Créer un compte

1. Allez sur https://render.com
2. Créez un compte (gratuit)

#### Étape 2 : Créer un nouveau service

1. Cliquez sur "New +" > "Web Service"
2. Connectez votre repository GitHub
3. Sélectionnez votre repository HannaCam

#### Étape 3 : Configurer le service

**Build Command** :
```bash
cd BackEnd && mvn clean package -DskipTests
```

**Start Command** :
```bash
cd BackEnd && java -jar target/HannaCam-0.0.1-SNAPSHOT.jar
```

**Environment** : `Java`

#### Étape 4 : Ajouter les variables d'environnement

Dans l'onglet "Environment", ajoutez toutes les variables (comme pour Railway).

#### Étape 5 : Déployer

1. Cliquez sur "Create Web Service"
2. Render va compiler et déployer
3. Attendez 5-10 minutes
4. Vous obtiendrez une URL (ex: `votre-app.onrender.com`)

---

### Méthode 3 : Heroku

#### Étape 1 : Installer Heroku CLI

1. Téléchargez depuis : https://devcenter.heroku.com/articles/heroku-cli
2. Installez et connectez-vous : `heroku login`

#### Étape 2 : Créer une application

```bash
cd BackEnd
heroku create votre-app-hannacam
```

#### Étape 3 : Configurer les variables d'environnement

```bash
heroku config:set STRIPE_SECRET_KEY=sk_live_votre_cle
heroku config:set STRIPE_PUBLISHABLE_KEY=pk_live_votre_cle
heroku config:set EMAIL_PASSWORD=votre_mot_de_passe
heroku config:set APP_FRONTEND_URL=https://votre-site-frontend.com
```

#### Étape 4 : Créer un fichier Procfile

Créez un fichier `Procfile` dans le dossier `BackEnd` :

```
web: java -jar target/HannaCam-0.0.1-SNAPSHOT.jar
```

#### Étape 5 : Déployer

```bash
mvn clean package
git add .
git commit -m "Prepare for deployment"
git push heroku main
```

---

## 🎨 Déploiement du Frontend

### Option 1 : Netlify (Recommandé - Gratuit et facile)

#### Étape 1 : Créer un compte

1. Allez sur https://www.netlify.com
2. Créez un compte (gratuit)

#### Étape 2 : Déployer

1. Cliquez sur "Add new site" > "Import an existing project"
2. Connectez votre repository GitHub
3. Sélectionnez votre repository HannaCam
4. **Build settings** :
   - Build command : (laissez vide)
   - Publish directory : `/` (racine)

#### Étape 3 : Configurer les variables d'environnement

1. Allez dans "Site settings" > "Environment variables"
2. Ajoutez :
   ```
   API_BASE_URL=https://votre-backend.railway.app
   ```

#### Étape 4 : Modifier script.js

Dans votre repository, modifiez `script.js` ligne 69 :

```javascript
// Remplacer cette ligne :
const API_BASE_URL = 'http://localhost:8080';

// Par :
const API_BASE_URL = process.env.API_BASE_URL || 'https://votre-backend.railway.app';
```

Ou créez un fichier `netlify.toml` à la racine :

```toml
[build]
  publish = "."

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### Étape 5 : Déployer

1. Netlify va automatiquement déployer votre site
2. Vous obtiendrez une URL (ex: `votre-site.netlify.app`)
3. Vous pouvez aussi configurer un nom de domaine personnalisé

---

### Option 2 : Vercel

1. Allez sur https://vercel.com
2. Créez un compte
3. Importez votre repository GitHub
4. Vercel détectera automatiquement que c'est un site statique
5. Déployez !

---

### Option 3 : GitHub Pages (Gratuit mais limité)

1. Dans votre repository GitHub, allez dans "Settings" > "Pages"
2. Sélectionnez la branche `main` comme source
3. GitHub Pages déploiera automatiquement votre site
4. URL : `https://votre-username.github.io/HannaCam`

⚠️ **Note** : GitHub Pages ne supporte pas les variables d'environnement. Vous devrez modifier `script.js` directement avec l'URL de votre backend.

---

## ⚙️ Configuration finale

### Étape 1 : Mettre à jour l'URL du frontend dans le backend

Dans votre plateforme d'hébergement backend (Railway, Render, etc.), mettez à jour la variable :

```
APP_FRONTEND_URL=https://votre-site-frontend.netlify.app
```

### Étape 2 : Mettre à jour l'URL du backend dans le frontend

Dans `script.js`, remplacez :

```javascript
const API_BASE_URL = 'https://votre-backend.railway.app';
```

### Étape 3 : Configurer CORS

Dans `SecurityConfig.java`, assurez-vous que l'URL de votre frontend est dans la liste des origines autorisées :

```java
configuration.setAllowedOrigins(Arrays.asList(
    "https://votre-site-frontend.netlify.app",
    "https://www.votre-domaine.com"
));
```

### Étape 4 : Configurer Stripe

1. Dans votre Dashboard Stripe, allez dans **Paramètres > Webhooks**
2. Ajoutez une URL de webhook : `https://votre-backend.railway.app/api/stripe/webhook`
3. Sélectionnez les événements : `checkout.session.completed`, `payment_intent.succeeded`

---

## 🧪 Tests et vérification

### Checklist de vérification

- [ ] Le backend est accessible (testez l'URL dans le navigateur)
- [ ] Le frontend s'affiche correctement
- [ ] Les requêtes API fonctionnent (ouvrez la console du navigateur F12)
- [ ] Les paiements Stripe fonctionnent (testez avec une carte de test)
- [ ] Les emails sont envoyés
- [ ] Les rendez-vous sont créés dans la base de données
- [ ] Le calendrier affiche les créneaux disponibles
- [ ] Les messages de contact sont reçus

### Tester les paiements en production

⚠️ **ATTENTION** : En mode LIVE, les paiements sont **réels** !

Pour tester sans risquer de vrais paiements :
1. Utilisez les cartes de test Stripe en mode LIVE :
   - Carte réussie : `4242 4242 4242 4242`
   - Date : n'importe quelle date future
   - CVC : n'importe quel code à 3 chiffres

2. Ou créez un compte de test Stripe séparé pour les tests

### Vérifier les logs

Sur votre plateforme d'hébergement :
- Railway : Onglet "Deployments" > Cliquez sur un déploiement > "View Logs"
- Render : Onglet "Logs"
- Heroku : `heroku logs --tail`

---

## 🔒 Sécurité en production

### Checklist de sécurité

- [ ] ✅ Utilisez HTTPS (obligatoire pour Stripe)
- [ ] ✅ Les clés Stripe LIVE sont dans les variables d'environnement (pas dans le code)
- [ ] ✅ Le mot de passe email est dans les variables d'environnement
- [ ] ✅ CORS est configuré avec les bonnes URLs
- [ ] ✅ La console H2 est désactivée en production
- [ ] ✅ Les endpoints sensibles sont protégés
- [ ] ✅ Vous avez une sauvegarde de la base de données

### Désactiver H2 Console en production

Dans `application.properties`, ajoutez :

```properties
# Désactiver H2 console en production
spring.h2.console.enabled=false
```

Ou utilisez un profil Spring :

```properties
# application-prod.properties
spring.h2.console.enabled=false
spring.datasource.url=jdbc:mysql://...
```

---

## 🆘 Résolution de problèmes

### Le backend ne démarre pas

**Vérifiez** :
1. Les variables d'environnement sont bien configurées
2. Le port est correct (généralement géré automatiquement)
3. Les logs d'erreur dans votre plateforme

### Les requêtes CORS échouent

**Solution** :
1. Vérifiez que l'URL du frontend est dans `SecurityConfig.java`
2. Vérifiez que `APP_FRONTEND_URL` est correcte
3. Redéployez le backend

### Les paiements ne fonctionnent pas

**Vérifiez** :
1. Les clés Stripe LIVE sont correctes
2. L'URL de retour (`APP_FRONTEND_URL`) est correcte
3. Les webhooks Stripe sont configurés
4. Les logs Stripe dans le Dashboard

### Les emails ne sont pas envoyés

**Vérifiez** :
1. Le mot de passe d'application Gmail est correct
2. La validation en deux étapes est activée
3. Les variables d'environnement email sont configurées

---

## 📞 Support

Si vous rencontrez des problèmes :

1. Vérifiez les logs de votre plateforme d'hébergement
2. Vérifiez la console du navigateur (F12)
3. Consultez la documentation de votre plateforme
4. Vérifiez les logs Stripe dans le Dashboard

---

## ✅ Résumé rapide

1. **Backend** : Déployez sur Railway/Render/Heroku
2. **Frontend** : Déployez sur Netlify/Vercel
3. **Variables d'environnement** : Configurez sur les deux plateformes
4. **URLs** : Mettez à jour dans le code et les configurations
5. **Testez** : Vérifiez que tout fonctionne
6. **Sécurité** : Vérifiez la checklist de sécurité

**🎉 Félicitations ! Votre site est maintenant en ligne !**

