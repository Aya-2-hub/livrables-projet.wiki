# Gestion des Erreurs

## Format Standard d'Erreur

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded",
    "details": {
      "retry_after": 30,
      "limit": 100,
      "period": "minute"
    },
    "documentation_url": "https://github.com/Aya-2-hub/livrables-projet/wiki/Gestion-des-Erreurs#rate-limit-exceeded"
  }
}
```

## Codes d'Erreur Standardisés

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Request validation failed |
| `UNAUTHORIZED` | 401 | Authentication required |
| `RATE_LIMIT_EXCEEDED` | 429 | Rate limit exceeded |
| `INTERNAL_ERROR` | 500 | Internal server error |

## Politique de Retry

```yaml
max_attempts: 3
backoff:
  initial: 100    # ms
  multiplier: 2
  max: 3000       # ms
retryable_errors:
  - "NETWORK_ERROR"
  - "RATE_LIMIT_EXCEEDED" 
  - "SERVICE_UNAVAILABLE"
```

## Erreurs Spécifiques GenAI

| Code | Cause | Solution |
|------|-------|----------|
| `MODEL_OVERLOADED` | Model busy | Retry with backoff |
| `CONTENT_FILTERED` | Content policy | Modify prompt |
| `MAX_TOKENS_EXCEEDED` | Prompt too long | Reduce prompt size |

## Monitoring des Erreurs

```bash
# Alertes configurables
error_rate > 5%          # → Warning
error_rate > 10%         # → Critical
duration_p95 > 1000ms    # → Warning
```

[Retour à l'accueil](Home)