# Configuration Stripe pour HannaCam

## Prérequis

1. Créer un compte Stripe sur https://stripe.com
2. Récupérer vos clés API depuis le dashboard Stripe

## Configuration

### 1. Clés Stripe

Ajoutez vos clés Stripe dans le fichier `BackEnd/src/main/resources/application.properties` :

```properties
stripe.secret.key=sk_test_votre_cle_secrete
stripe.publishable.key=pk_test_votre_cle_publique
app.frontend.url=http://localhost:5500
```

**Note :** Pour la production, utilisez les clés en mode `live` (sk_live_... et pk_live_...)

### 2. Variables d'environnement (recommandé)

Pour plus de sécurité, utilisez des variables d'environnement :

**Windows (PowerShell) :**
```powershell
$env:STRIPE_SECRET_KEY="sk_test_votre_cle_secrete"
$env:STRIPE_PUBLISHABLE_KEY="pk_test_votre_cle_publique"
$env:APP_FRONTEND_URL="http://localhost:5500"
```

**Linux/Mac :**
```bash
export STRIPE_SECRET_KEY="sk_test_votre_cle_secrete"
export STRIPE_PUBLISHABLE_KEY="pk_test_votre_cle_publique"
export APP_FRONTEND_URL="http://localhost:5500"
```

### 3. URL du frontend

Assurez-vous que `app.frontend.url` pointe vers l'URL de votre frontend. 
Par défaut, c'est `http://localhost:5500` (si vous utilisez Live Server dans VS Code).

Pour la production, changez cette valeur pour l'URL de votre site.

## Flux de paiement

1. L'utilisateur remplit le formulaire de rendez-vous
2. Au clic sur "Confirmer le rendez-vous", une session de paiement Stripe est créée
3. L'utilisateur est redirigé vers Stripe Checkout pour payer l'acompte de 10€
4. Après le paiement réussi, l'utilisateur est redirigé vers `payment-success.html`
5. La page vérifie le paiement et crée le RDV dans la base de données
6. Un email de confirmation est envoyé à l'utilisateur et à Hanna

## Test en mode développement

Stripe fournit des cartes de test pour le mode développement :

- **Carte réussie :** 4242 4242 4242 4242
- **Carte refusée :** 4000 0000 0000 0002
- **Date d'expiration :** N'importe quelle date future (ex: 12/34)
- **CVC :** N'importe quel code à 3 chiffres (ex: 123)
- **Code postal :** N'importe quel code postal (ex: 75001)

## Dépannage

### Erreur : "Invalid API Key"
- Vérifiez que vos clés Stripe sont correctes dans `application.properties`
- Assurez-vous d'utiliser les clés en mode `test` pour le développement

### Erreur : "No such checkout session"
- Vérifiez que la session ID est correctement passée dans l'URL
- Assurez-vous que la session n'a pas expiré (les sessions Stripe expirent après 24h)

### Le paiement n'est pas vérifié
- Vérifiez que le statut de paiement est bien "paid" dans Stripe
- Vérifiez les logs du backend pour voir les erreurs éventuelles

## Production

Pour passer en production :

1. Remplacez les clés `test` par les clés `live` dans Stripe
2. Mettez à jour `app.frontend.url` avec l'URL de production
3. Configurez les webhooks Stripe pour une vérification plus robuste (optionnel)
4. Testez soigneusement avant de mettre en production

## Support

Pour plus d'informations sur Stripe, consultez la documentation officielle :
https://stripe.com/docs

