# Guide d'Intégration Complet

## Pré-requis d'Intégration

### Environnement de Développement
```bash
# Node.js
node --version  # >= 18.0.0

# Python
python --version  # >= 3.9

# Outils
curl --version
```

### Compte API
1. Créer un compte sur [GenAI Portal](https://portal.genai.com)
2. Générer une API Key
3. Configurer les permissions nécessaires

## Intégration Express

### Installation SDK
```bash
# Node.js
npm install @genai/sdk

# Python
pip install genai-sdk

# Go
go get github.com/genai/sdk
```

### Premier Appel API
```javascript
// JavaScript
import { GenAI } from '@genai/sdk';

const client = new GenAI({
  apiKey: process.env.GENAI_API_KEY
});

const response = await client.generate({
  prompt: "Hello, how are you?",
  model: "gpt-4"
});

console.log(response.text);
```

## Intégration Avancée

### Configuration Recommandée
```javascript
const client = new GenAI({
  apiKey: process.env.GENAI_API_KEY,
  timeout: 30000,  // 30 seconds
  maxRetries: 3,
  baseURL: process.env.GENAI_BASE_URL || 'https://api.genai.com/v1'
});
```

### Gestion des Erreurs
```javascript
try {
  const response = await client.generate({ prompt: "Hello" });
} catch (error) {
  if (error.code === 'RATE_LIMIT_EXCEEDED') {
    console.log('Rate limit exceeded, retrying...');
    await new Promise(resolve => setTimeout(resolve, 1000));
    // retry logic
  } else if (error.code === 'AUTHENTICATION_ERROR') {
    console.log('Invalid API key');
  } else {
    console.log('Unexpected error:', error.message);
  }
}
```

## Patterns d'Intégration

### Pattern Async avec Callbacks
```javascript
// Pour les long-running operations
const stream = await client.generateStream({
  prompt: "Long prompt...",
  onChunk: (chunk) => {
    console.log('Received chunk:', chunk.text);
  },
  onComplete: (response) => {
    console.log('Complete response:', response);
  },
  onError: (error) => {
    console.error('Error:', error);
  }
});
```

### Pattern Batch Processing
```javascript
// Pour le processing par lots
const batch = await client.createBatch({
  requests: [
    { prompt: "Prompt 1" },
    { prompt: "Prompt 2" },
    { prompt: "Prompt 3" }
  ]
});

// Check batch status later
const status = await client.getBatchStatus(batch.id);
```

## Monitoring d'Intégration

### Métriques à Tracker
```javascript
const metrics = {
  success_rate: 0.99,  // > 99% success
  latency_p95: 250,    // < 250ms P95
  error_rate: 0.01,    // < 1% errors
  usage: {
    daily: 1000,
    monthly: 30000
  }
};
```

### Logging Recommandé
```javascript
logger.info('GenAI API Call', {
  endpoint: '/v1/generate',
  duration: 150,
  tokens_used: 500,
  model: 'gpt-4',
  success: true
});
```

## Optimisations de Performance

### Caching Strategy
```javascript
// Cache les réponses pour prompts identiques
const cache = new Map();

async function generateWithCache(prompt) {
  if (cache.has(prompt)) {
    return cache.get(prompt);
  }
  
  const response = await client.generate({ prompt });
  cache.set(prompt, response);
  return response;
}
```

### Connection Pooling
```javascript
// Réutiliser les connections HTTP
const httpsAgent = new https.Agent({
  keepAlive: true,
  maxSockets: 100,
  timeout: 30000
});

const client = new GenAI({
  apiKey: process.env.GENAI_API_KEY,
  httpAgent: httpsAgent
});
```

## Sécurité d'Intégration

### Protection des API Keys
```javascript
const apiKey = process.env.GENAI_API_KEY; // Variable d'environnement
```

### Validation des Inputs
```javascript
function validatePrompt(prompt) {
  if (typeof prompt !== 'string') {
    throw new Error('Prompt must be a string');
  }
  
  if (prompt.length > 10000) {
    throw new Error('Prompt too long');
  }
  
  // Validation content
  if (containsSensitiveData(prompt)) {
    throw new Error('Prompt contains sensitive data');
  }
}
```

[Retour à l'accueil](Home)