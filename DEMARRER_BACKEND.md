# 🚀 Guide de Démarrage du Backend Spring Boot

## ⚠️ Problème : ERR_CONNECTION_REFUSED

Si vous voyez l'erreur `ERR_CONNECTION_REFUSED` dans la console du navigateur, cela signifie que le backend Spring Boot n'est pas démarré.

## 📋 Prérequis

1. **Java 17** installé (vérifiez avec `java -version`)
2. **Maven** installé (ou utilisez le wrapper Maven inclus : `mvnw` ou `mvnw.cmd`)

## 🔧 Démarrage du Backend

### Option 1 : Utiliser le wrapper Maven (Recommandé)

#### Windows (PowerShell ou CMD)

```powershell
# Naviguer vers le dossier BackEnd
cd BackEnd

# Démarrer l'application
.\mvnw.cmd spring-boot:run
```

#### Linux/Mac

```bash
# Naviguer vers le dossier BackEnd
cd BackEnd

# Rendre le script exécutable (première fois seulement)
chmod +x mvnw

# Démarrer l'application
./mvnw spring-boot:run
```

### Option 2 : Utiliser Maven installé

```bash
cd BackEnd
mvn spring-boot:run
```

### Option 3 : Utiliser un IDE (IntelliJ IDEA, Eclipse, VS Code)

1. Ouvrir le projet dans votre IDE
2. Localiser la classe `HannaCamApplication.java`
3. Cliquer sur le bouton "Run" ou faire un clic droit > "Run"

## ✅ Vérification

Une fois le backend démarré, vous devriez voir dans la console :

```
Started HannaCamApplication in X.XXX seconds
```

Et le serveur sera accessible sur : `http://localhost:8080`

## 🧪 Tester que le backend fonctionne

Ouvrez votre navigateur et allez sur :
- `http://localhost:8080/api/rdv/all` - Devrait retourner `[]` (liste vide)

Ou utilisez curl :

```bash
curl http://localhost:8080/api/rdv/all
```

## 🔍 Vérifier les clés Stripe

Au démarrage, vérifiez les logs. Vous ne devriez **PAS** voir :
```
⚠️ ATTENTION: Clé API Stripe non configurée!
```

Si vous voyez ce message, cela signifie que les clés Stripe ne sont pas correctement configurées dans `application.properties`.

## 🐛 Problèmes courants

### Erreur : "Port 8080 already in use"

Le port 8080 est déjà utilisé par une autre application.

**Solution 1 :** Arrêter l'autre application
**Solution 2 :** Changer le port dans `application.properties` :
```properties
server.port=8081
```
Et mettre à jour `API_BASE_URL` dans `script.js` :
```javascript
const API_BASE_URL = 'http://localhost:8081';
```

### Erreur : "Java not found"

Java n'est pas installé ou n'est pas dans le PATH.

**Solution :** Installer Java 17 et ajouter au PATH

### Erreur : "Maven not found"

Si vous n'utilisez pas le wrapper Maven, installez Maven ou utilisez `mvnw`/`mvnw.cmd`.

### Le backend démarre mais les requêtes échouent

1. Vérifiez que le backend est bien sur le port 8080
2. Vérifiez que le CORS est bien configuré (déjà fait avec `@CrossOrigin`)
3. Vérifiez les logs du backend pour voir les erreurs détaillées

## 📝 Commandes utiles

### Arrêter le backend

Appuyez sur `Ctrl+C` dans le terminal où le backend tourne.

### Voir les logs

Les logs s'affichent directement dans la console. Pour plus de détails, vous pouvez activer le mode debug dans `application.properties` :

```properties
logging.level.com.example.demo=DEBUG
```

## 🚀 Démarrage rapide (Résumé)

```bash
# 1. Aller dans le dossier BackEnd
cd BackEnd

# 2. Démarrer l'application
# Windows :
.\mvnw.cmd spring-boot:run

# Linux/Mac :
./mvnw spring-boot:run

# 3. Attendre le message "Started HannaCamApplication"
# 4. Le backend est maintenant accessible sur http://localhost:8080
```

## 🔄 Workflow complet

1. **Démarrer le backend** (dans un terminal)
   ```bash
   cd BackEnd
   ./mvnw spring-boot:run
   ```

2. **Démarrer le frontend** (dans un autre terminal ou via un serveur web)
   - Ouvrir `index.html` dans un navigateur
   - Ou utiliser un serveur local (Live Server dans VS Code, Python http.server, etc.)

3. **Tester l'application**
   - Aller sur `http://localhost:5500/rdv.html` (ou votre URL frontend)
   - Remplir le formulaire de rendez-vous
   - Le paiement Stripe devrait fonctionner

## 📚 Ressources

- Documentation Spring Boot : https://spring.io/projects/spring-boot
- Guide Maven : https://maven.apache.org/guides/

