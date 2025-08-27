# Protocole REST API

## Standards Obligatoires
```yaml
openapi: 3.0.0
info:
  title: GenAI REST API
  version: 1.0.0
  description: Standard REST API for GenAI services
```

##  Endpoints Standards

### POST /v1/generate
```http
POST /v1/generate HTTP/1.1
Content-Type: application/json
Authorization: Bearer your_api_key_here

{
  "prompt": "Explain quantum computing in simple terms",
  "model": "gpt-4",
  "max_tokens": 500
}
```

### Réponse Success
```json
{
  "id": "gen_123456789",
  "object": "text_completion",
  "created": 1675200000,
  "model": "gpt-4",
  "choices": [
    {
      "text": "Quantum computing uses qubits...",
      "index": 0,
      "logprobs": null,
      "finish_reason": "length"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 490,
    "total_tokens": 500
  }
}
```

##  Codes HTTP

| Code | Signification |
|------|---------------|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 429 | Rate Limit Exceeded |
| 500 | Internal Server Error |

## Pagination

```json
{
  "data": [],
  "pagination": {
    "total": 100,
    "page": 1,
    "per_page": 20,
    "total_pages": 5
  },
  "links": {
    "self": "/v1/resources?page=1",
    "self": "/v1/resources?page=1",
    "next": "/v1/resources?page=2",
    "prev": null
  }
}
```

## Rate Limiting
- 100 requests/minute par clé API
- Headers de réponse:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95  
X-RateLimit-Reset: 1675200060
```

[⬆️ Retour à l'accueil](Home)

