# Guide de Dépannage

## Problèmes Courants

### API Key Invalid
**Symptôme:** `401 Unauthorized`  
**Solution:**
```bash
# Vérifier la key
echo $GENAI_API_KEY

# Régénérer une nouvelle key
curl -X POST https://portal.genai.com/keys \
  -H "Authorization: Bearer sk_your_master_key" \
  -d '{"name": "new-key"}'
```

### Rate Limit Exceeded
**Symptôme:** `429 Too Many Requests`  
**Solution:**
```javascript
// Ajouter des retries avec backoff
async function withRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.code === 'RATE_LIMIT_EXCEEDED') {
        await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, i)));
      } else {
        throw error;
      }
    }
  }
}
```

### Timeout Errors
**Symptôme:** `Timeout after 30000ms`  
**Solution:**
```javascript
// Augmenter le timeout
const client = new GenAI({
  apiKey: process.env.GENAI_API_KEY,
  timeout: 60000  // 60 seconds
});

// Ou utiliser le streaming
const stream = await client.generateStream({
  prompt: "Long prompt...",
  onChunk: (chunk) => console.log(chunk.text)
});
```

## Diagnostic Avancé

### Debug Logging
```javascript
// Activer les logs de debug
const client = new GenAI({
  apiKey: process.env.GENAI_API_KEY,
  debug: true  // ← Active les logs détaillés
});

// Ou avec environment variable
export GENAI_DEBUG=true
```

### Request Inspection
```bash
# Capturer la requête exacte
curl -v -X POST https://api.genai.com/v1/generate \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GENAI_API_KEY" \
  -d '{"prompt":"Test prompt"}'
```

## Outils de Diagnostic

### Health Check
```bash
# Vérifier le statut de l'API
curl https://api.genai.com/health

# Expected response:
# {"status":"healthy","version":"1.0.0","timestamp":"2024-01-15T10:00:00Z"}
```

### Performance Testing
```bash
# Test de charge simple
wrk -t4 -c100 -d30s https://api.genai.com/v1/health
```

## Solutions par Environnement

### Problèmes Node.js
```bash
# Clear le cache npm
rm -rf node_modules package-lock.json
npm install

# Vérifier la version
node --version
```

### Problèmes Python
```bash
# Vérifier l'environnement virtuel
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Problèmes Docker
```bash
# Rebuild les images
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

## Checklist de Dépannage

### [ ] API Access
- [ ] API Key valide
- [ ] Permissions suffisantes
- [ ] Rate limits respectés

### [ ] Network
- [ ] Internet connection active
- [ ] DNS resolution working
- [ ] Firewall permissions

### [ ] Application
- [ ] SDK version correcte
- [ ] Configuration valide
- [ ] Error handling implémenté

## Support Technique

### Fichier de Debug
```bash
# Générer un rapport de debug
curl -s https://api.genai.com/debug | jq . > debug-report.json
```

### Contacter le Support
```bash
# Inclure ces informations:
- Version SDK
- Message d'erreur exact
- Request ID si disponible
- Timestamp de l'erreur
```

[Retour à l'accueil](Home)