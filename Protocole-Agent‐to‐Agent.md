# Protocole Agent-to-Agent (A2A)

## Format des Messages

### Structure de Base
```json
{
  "id": "msg_123456789",
  "method": "agent.generate",
  "params": {
    "prompt": "Hello world",
    "model": "gpt-4"
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Réponse Success
```json
{
  "id": "msg_123456789",
  "result": {
    "text": "Hello! How can I help you today?",
    "tokens_used": 15
  },
  "timestamp": "2024-01-15T10:30:01Z"
}
```

### Réponse Erreur
```json
{
  "id": "msg_123456789",
  "error": {
    "code": "MODEL_UNAVAILABLE",
    "message": "Requested model is currently unavailable"
  },
  "timestamp": "2024-01-15T10:30:01Z"
}
```

## Méthodes Standardisées

### `agent.capabilities`
```json
{
  "method": "agent.capabilities",
  "params": {}
}
```

### `Réponse`
```json
{
  "result": {
    "capabilities": ["text_generation", "image_analysis", "sentiment_analysis"],
    "models": ["gpt-4", "claude-2", "llama-2"],
    "max_tokens": 4000
  }
}
```

### `generation.text`
```json
{
  "method": "generation.text",
  "params": {
    "prompt": "Explain quantum computing",
    "temperature": 0.7,
    "max_tokens": 500
  }
}
```

## Configuration WebSocket

### Connection
```javascript
const socket = new WebSocket('ws://localhost:8765/agents');

socket.onopen = () => {
  socket.send(JSON.stringify({
    id: 'conn_001',
    method: 'agent.register',
    params: {
      agent_type: 'text_generator',
      capabilities: ['generation', 'summarization']
    }
  }));
};
```

### Heartbeat Obligatoire
```json
{
  "method": "heartbeat",
  "params": {
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

## Quality of Service

| Niveau | Garantie | Usage |
|--------|----------|-------|
| Q0 | At most once | Metrics, logging |
| Q1 | At least once | Default pour la plupart des messages |
| Q2 | Exactly once | Transactions critiques |

## Implementation Example

```python
class A2AAgent:
    def __init__(self, websocket_url):
        self.ws = websocket.WebSocket()
        self.ws.connect(websocket_url)
        
    def send_message(self, method, params):
        message = {
            "id": str(uuid.uuid4()),
            "method": method,
            "params": params,
            "timestamp": datetime.now().isoformat()
        }
        self.ws.send(json.dumps(message))
        
        response = json.loads(self.ws.recv())
        return response
```

## Métriques de Performance

| Métrique | Valeur Cible |
|----------|-------------|
| Latence message | < 100ms |
| Débit | 1000 msg/s |
| Disponibilité | 99.95% |

[Retour à l'accueil](Home)