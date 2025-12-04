# Diagrama AWS (Mermaid)

```mermaid
flowchart TD

A[Usuários / Aplicações Internas] --> B[API / Scripts Internos]

B --> C[AWS Lambda]
C -->|Processamento sob demanda| D[S3 Standard]

D -->|Backups / Arquivos antigos| E[S3 Glacier]

B --> F[Ambiente de Testes / Processamento Batch]
F -->|Execução econômica| G[EC2 Spot Instances]

subgraph AWS Cloud
C
D
E
G
end
```
