# Standards d'Authentification

Ce document définit les standards d'authentification et d'autorisation pour tous les services GenAI.

## Méthodes d'Authentification

### API Keys (Primary)
```http
Authorization: Bearer sk_1234567890abcdef
```

### JWT Tokens (Internal)
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### OAuth2 (External Apps)
```http
Authorization: Bearer ya29.a0AfB_byz3...
```

## Validation des API Keys

### Format
```
sk_[a-zA-Z0-9]{16}   # Standard key
pk_[a-zA-Z0-9]{16}   # Public key (frontend)
rk_[a-zA-Z0-9]{16}   # Restricted key
```

## Sécurité des Keys

### Rotation Obligatoire
```yaml
key_rotation:
  user_keys: 90 days    # Rotation tous les 90 jours
  service_keys: 365 days
  emergency_rotation: immediate
```

### Révocation
```bash
# Révoquer une key
curl -X DELETE https://api.genai.com/v1/keys/sk_123456789 \
  -H "Authorization: Bearer sk_admin_key"
```

## Scopes et Permissions

### Scopes Standards
```yaml
scopes:
  - name: "generation:create"
    description: "Create text generations"
    
  - name: "models:read"
    description: "Read model information"
    
  - name: "files:write"
    description: "Upload and manage files"
```

### Validation des Permissions
```python
def require_scope(required_scope):
    def decorator(f):
        @functools.wraps(f)
        def decorated_function(*args, **kwargs):
            token = get_token_from_request()
            if required_scope not in token.scopes:
                raise PermissionDeniedError()
            return f(*args, **kwargs)
        return decorated_function
    return decorator
```

## Sécurité Avancée

### Rate Limiting par Key
```yaml
rate_limits:
  default: 100 requests/minute
  premium: 1000 requests/minute
  internal: 10000 requests/minute
```

### Détection d'Anomalies
```python
def detect_anomalous_behavior(api_key, request):
    # Check sudden traffic spike
    # Check geographic anomalies
    # Check behavior patterns
    if is_suspicious(api_key, request):
        revoke_key(api_key)
        alert_security_team(api_key, request)
```

[Retour à l'accueil](Home)