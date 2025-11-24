# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-party-entity-master.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-party-entity-master.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-party-entity-master.state.mcp.create` - Criação de novo MCP
- `mcp-party-entity-master.state.mcp.update` - Atualização de MCP existente
- `mcp-party-entity-master.state.mcp.delete` - Exclusão de MCP
- `mcp-party-entity-master.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-party-entity-master.state.events.>` - Todos os eventos de estado
- `mcp-party-entity-master.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-party-entity-master.state.events.template` - Eventos relacionados a templates
- `mcp-party-entity-master.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-party-entity-master.state.cache.invalidate` - Invalidação de cache
- `mcp-party-entity-master.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-party-entity-master.mcp.generate` - Geração de projeto MCP
- `mcp-party-entity-master.mcp.validate` - Validação de projeto MCP
- `mcp-party-entity-master.mcp.deploy` - Deploy de projeto MCP
- `mcp-party-entity-master.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-party-entity-master.mcp.handlers.>` - Todos os handlers MCP
- `mcp-party-entity-master.mcp.handlers.tools` - Handlers de tools
- `mcp-party-entity-master.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-party-entity-master.ai.chat` - Requisições de chat
- `mcp-party-entity-master.ai.rag` - Operações de RAG
- `mcp-party-entity-master.ai.memory` - Operações de memória
- `mcp-party-entity-master.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-party-entity-master.ai.models.>` - Operações com modelos
- `mcp-party-entity-master.ai.models.load` - Carregamento de modelo
- `mcp-party-entity-master.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-party-entity-master.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-party-entity-master.infrastructure.storage.>` - Operações de storage
- `mcp-party-entity-master.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-party-entity-master.services.orchestration.>` - Operações de orquestração
- `mcp-party-entity-master.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-party-entity-master.monitoring.metrics.>` - Publicação de métricas
- `mcp-party-entity-master.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-party-entity-master.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-party-entity-master.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-party-entity-master.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-party-entity-master.<componente>.<evento>` ou `mcp-party-entity-master.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-party-entity-master-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-party-entity-master.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-party-entity-master.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-party-entity-master.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-party-entity-master.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

