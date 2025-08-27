# 📚 Model Context Protocol (MCP)

## 🎯 Overview

MCP permet aux modèles AI d'accéder dynamiquement à des ressources externes via un serveur de context.

## 🏗️ Architecture

```mermaid
graph LR
    A[Modèle AI] --> B[Client MCP]
    B --> C[Serveur MCP]
    C --> D[(Base de Données)]
    C --> E[📁 Système de Fichiers]
    C --> F[🌐 APIs Externes]
```

## 📋 Méthodes JSON-RPC

### Initialization
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocol_version": "2024.11.05",
    "capabilities": {
      "resources": ["list", "read"],
      "prompts": ["list", "get"]
    }
  }
}
```

### `resources/list`
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "resources/list",
  "params": {}
}
```

**Réponse:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resources": [
      {
        "uri": "file:///data/docs/report.md",
        "name": "Monthly Report",
        "type": "text/markdown",
        "size": 2048
      }
    ]
  }
}
```

## 📁 Types de Resources Supportées

| Type | URI Pattern | Description |
|------|-------------|-------------|
| Fichier | `file:///path/to/file` | Fichiers locaux |
| Database | `db://table/id` | Entrées base de données |
| API | `api://endpoint` | Appels API externes |
| Memory | `memory://session/data` | Données de session |

## 🔧 Serveur MCP Example

```python
class MCPServer:
    def handle_resources_list(self, params):
        return {
            "resources": [
                {
                    "uri": "file:///data/docs/api.md",
                    "name": "API Documentation",
                    "type": "text/markdown"
                }
            ]
        }
    
    def handle_resources_read(self, params):
        uri = params["uri"]
        if uri.startswith("file://"):
            path = uri[7:]
            with open(path, 'r') as f:
                content = f.read()
            return {"content": content}
```

## 🚀 Client MCP Example

```javascript
class MCPClient {
    async initialize() {
        const response = await this.request('initialize', {
            protocol_version: '2024.11.05',
            capabilities: {}
        });
        return response;
    }
    
    async listResources() {
        return await this.request('resources/list', {});
    }
    
    async readResource(uri) {
        return await this.request('resources/read', {uri});
    }
}
```

## Debugging

```bash
# Lancer le serveur MCP
python -m mcp_server

# Tester avec curl
curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "resources/list",
    "params": {}
  }'
```

[Retour à l'accueil](Home)