# Configuration Rapide - Clés API Stripe

## 🔑 Obtenir vos clés API Stripe

1. **Créer un compte Stripe** (si vous n'en avez pas)
   - Allez sur https://stripe.com
   - Créez un compte gratuit

2. **Récupérer vos clés API de test**
   - Connectez-vous au Dashboard Stripe : https://dashboard.stripe.com
   - Allez dans **Developers** > **API keys**
   - Vous verrez deux clés :
     - **Publishable key** (commence par `pk_test_...`)
     - **Secret key** (commence par `sk_test_...`) - Cliquez sur "Reveal test key"

## ⚙️ Configuration - Option 1 : Fichier application.properties (Recommandé pour le développement)

1. Ouvrez le fichier : `BackEnd/src/main/resources/application.properties`

2. Remplacez les valeurs par défaut par vos vraies clés :

```properties
# Stripe Configuration
stripe.secret.key=sk_test_VOTRE_CLE_SECRETE_ICI
stripe.publishable.key=pk_test_VOTRE_CLE_PUBLIQUE_ICI
app.frontend.url=http://localhost:5500
```

**⚠️ IMPORTANT :** 
- Remplacez `VOTRE_CLE_SECRETE_ICI` par votre vraie clé secrète (commence par `sk_test_`)
- Remplacez `VOTRE_CLE_PUBLIQUE_ICI` par votre vraie clé publique (commence par `pk_test_`)
- Ne partagez JAMAIS votre clé secrète publiquement

## ⚙️ Configuration - Option 2 : Variables d'environnement (Recommandé pour la production)

### Windows (PowerShell)

```powershell
# Définir les variables d'environnement
$env:STRIPE_SECRET_KEY="sk_test_VOTRE_CLE_SECRETE_ICI"
$env:STRIPE_PUBLISHABLE_KEY="pk_test_VOTRE_CLE_PUBLIQUE_ICI"
$env:APP_FRONTEND_URL="http://localhost:5500"

# Démarrer l'application Spring Boot
cd BackEnd
./mvnw spring-boot:run
```

### Windows (CMD)

```cmd
set STRIPE_SECRET_KEY=sk_test_VOTRE_CLE_SECRETE_ICI
set STRIPE_PUBLISHABLE_KEY=pk_test_VOTRE_CLE_PUBLIQUE_ICI
set APP_FRONTEND_URL=http://localhost:5500
cd BackEnd
mvnw.cmd spring-boot:run
```

### Linux/Mac

```bash
export STRIPE_SECRET_KEY="sk_test_VOTRE_CLE_SECRETE_ICI"
export STRIPE_PUBLISHABLE_KEY="pk_test_VOTRE_CLE_PUBLIQUE_ICI"
export APP_FRONTEND_URL="http://localhost:5500"
cd BackEnd
./mvnw spring-boot:run
```

## ✅ Vérification

1. Redémarrez votre application Spring Boot
2. Vérifiez les logs au démarrage - vous ne devriez plus voir le message d'avertissement
3. Testez le formulaire de rendez-vous

## 🧪 Tester le paiement

Utilisez les cartes de test Stripe :

- **Carte réussie :** `4242 4242 4242 4242`
- **Date d'expiration :** N'importe quelle date future (ex: `12/34`)
- **CVC :** N'importe quel code à 3 chiffres (ex: `123`)
- **Code postal :** N'importe quel code postal (ex: `75001`)

## 🔒 Sécurité

- ⚠️ **Ne commitez JAMAIS vos clés API dans Git**
- ✅ Utilisez des variables d'environnement en production
- ✅ Ajoutez `application.properties` au `.gitignore` si vous y mettez vos clés
- ✅ Utilisez des clés différentes pour le développement et la production

## 📝 Exemple de fichier .gitignore

Si vous voulez protéger vos clés, ajoutez dans `.gitignore` :

```
# Stripe keys (si vous les mettez dans application.properties)
BackEnd/src/main/resources/application-local.properties
```

Puis créez un fichier `application-local.properties` pour vos clés locales (non versionné).

## 🆘 Problèmes courants

### Erreur : "Invalid API Key provided"

- Vérifiez que vous avez copié la clé complète (commence par `sk_test_` ou `pk_test_`)
- Vérifiez qu'il n'y a pas d'espaces avant/après la clé
- Redémarrez l'application après avoir modifié les clés

### Erreur : "No such API key"

- Vérifiez que vous utilisez les clés de **test** (pas les clés de production)
- Vérifiez que votre compte Stripe est actif

## 📚 Ressources

- Dashboard Stripe : https://dashboard.stripe.com/test/apikeys
- Documentation Stripe : https://stripe.com/docs
- Guide de test : https://stripe.com/docs/testing

pk_test_51SRYvsDYHHmO3Tnj8fMrMvVLV2MFRJ8arY85ucVJX5Cx4lOn8bTgogVcL851pKDn6nzrtcGb1IluxizYNHNw0nsp00qo6n6Zi4
sk_test_51SRYvsDYHHmO3TnjnYrIM5Vg9wZa5cidKwiKwMfss66CsvtgD0ZwOwhHbAEcO9qZW7kXcOLPascEGBAN8O1J0D8A00zexuU3XG