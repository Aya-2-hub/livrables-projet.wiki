# Protocole gRPC

## Structure Proto

```protobuf
syntax = "proto3";

package genai.v1;

option go_package = "genai/v1;genaiv1";
option java_multiple_files = true;
option java_package = "com.genai.v1";

service GenerationService {
  rpc GenerateText(GenerateTextRequest) returns (GenerateTextResponse);
  rpc StreamText(GenerateTextRequest) returns (stream TextChunk);
}

message GenerateTextRequest {
  string prompt = 1;
  ModelParameters parameters = 2;
  optional string session_id = 3;
}

message GenerateTextResponse {
  string generated_text = 1;
  int32 tokens_used = 2;
  ModelMetadata model = 3;
  repeated Warning warnings = 4;
}
```

## Services Obligatoires

### Service Health
```protobuf
service Health {
  rpc Check(HealthCheckRequest) returns (HealthCheckResponse);
  rpc Watch(HealthCheckRequest) returns (stream HealthCheckResponse);
}
```

## Implementation Example

```python
# Python gRPC server example
class GenerationServicer(genai_pb2_grpc.GenerationServiceServicer):
    def GenerateText(self, request, context):
        response = generate_text(request.prompt, request.parameters)
        return genai_pb2.GenerateTextResponse(
            generated_text=response.text,
            tokens_used=response.tokens_used
        )
```

## Métriques de Performance

| Métrique | Valeur Cible |
|----------|-------------|
| Latence P95 | < 500ms |
| Availability | 99.9% |
| Error Rate | < 0.1% |

## Debugging

```bash
# Install grpcurl
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest

# Lister les services
grpcurl -plaintext localhost:50051 list

# Appeler une méthode
grpcurl -plaintext -d '{"prompt":"Hello"}' localhost:50051 genai.v1.GenerationService/GenerateText
```

[Retour à l'accueil](Home)