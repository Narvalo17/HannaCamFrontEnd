# 🚀 Guide de Déploiement Rapide - HannaCam

Guide simplifié pour déployer rapidement votre application.

---

## 📦 Option 1 : Railway (Le plus simple - 5 minutes)

### Backend sur Railway

1. **Créer un compte** : https://railway.app (connectez-vous avec GitHub)

2. **Nouveau projet** :
   - Cliquez sur "New Project"
   - "Deploy from GitHub repo"
   - Sélectionnez votre repository HannaCam

3. **Configurer** :
   - Railway détecte automatiquement Java
   - Cliquez sur votre service
   - Onglet "Variables" → Ajoutez :

```
STRIPE_SECRET_KEY=sk_live_votre_cle
STRIPE_PUBLISHABLE_KEY=pk_live_votre_cle
EMAIL_PASSWORD=votre_mot_de_passe_gmail
EMAIL_USERNAME=votre_email@gmail.com
APP_FRONTEND_URL=https://votre-site.netlify.app
```

4. **Base de données MySQL** :
   - Dans Railway : "New" → "Database" → "MySQL"
   - Railway génère automatiquement les variables
   - Ajoutez-les à votre service backend :
     ```
     DB_USERNAME=root
     DB_PASSWORD=le_mot_de_passe_généré
     DB_HOST=le_host_généré
     DB_PORT=3306
     DB_NAME=railway
     ```

5. **Activer MySQL dans application.properties** :
   - Décommentez les lignes MySQL
   - Commentez les lignes H2

6. **Déployer** : Railway déploie automatiquement !

✅ **URL backend** : `https://votre-app.railway.app`

---

### Frontend sur Netlify

1. **Créer un compte** : https://www.netlify.com (connectez-vous avec GitHub)

2. **Nouveau site** :
   - "Add new site" → "Import an existing project"
   - Sélectionnez votre repository HannaCam

3. **Build settings** :
   - Build command : (laissez vide)
   - Publish directory : `/`

4. **Variables d'environnement** :
   - "Site settings" → "Environment variables"
   - Ajoutez : `API_BASE_URL` = `https://votre-app.railway.app`

5. **Modifier script.js** :
   - Remplacez ligne 69 par :
   ```javascript
   const API_BASE_URL = window.API_BASE_URL || 'https://votre-app.railway.app';
   ```

6. **Déployer** : Netlify déploie automatiquement !

✅ **URL frontend** : `https://votre-site.netlify.app`

---

## 🔄 Mettre à jour les URLs

### Dans Railway (backend) :
Mettez à jour : `APP_FRONTEND_URL=https://votre-site.netlify.app`

### Dans SecurityConfig.java :
Ajoutez l'URL de votre frontend dans la liste CORS :
```java
configuration.setAllowedOrigins(Arrays.asList(
    "https://votre-site.netlify.app",
    "https://www.votre-domaine.com"
));
```

Redéployez le backend après cette modification.

---

## ✅ Checklist finale

- [ ] Backend déployé sur Railway
- [ ] Frontend déployé sur Netlify
- [ ] Variables d'environnement configurées
- [ ] URLs mises à jour
- [ ] CORS configuré
- [ ] Testez le site !

---

## 🧪 Tester

1. Ouvrez votre site Netlify
2. Testez la prise de rendez-vous
3. Testez un paiement (avec carte de test Stripe)
4. Vérifiez que les emails sont envoyés

---

## 🆘 Problèmes courants

**CORS Error** : Vérifiez que l'URL du frontend est dans SecurityConfig.java

**Backend ne démarre pas** : Vérifiez les variables d'environnement dans Railway

**Paiements ne fonctionnent pas** : Vérifiez les clés Stripe LIVE

**Emails ne sont pas envoyés** : Vérifiez le mot de passe d'application Gmail

---

**🎉 C'est tout ! Votre site est en ligne !**

Pour plus de détails, consultez `DEPLOIEMENT.md`

