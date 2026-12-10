# QueueMaster — Mensageria Assíncrona com MuleSoft e ActiveMQ

![MuleSoft Mule](https://img.shields.io/badge/Mule-4.9.0-00A0DF?style=for-the-badge&logo=mulesoft&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Apache ActiveMQ](https://img.shields.io/badge/Apache_ActiveMQ-5.15.16-D22128?style=for-the-badge&logo=apacheactivemq&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.8+-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![DataWeave](https://img.shields.io/badge/DataWeave-2.0-00A0DF?style=for-the-badge&logo=mulesoft&logoColor=white)

> Solução de **mensageria assíncrona** construída com **MuleSoft Mule 4** e **Apache ActiveMQ**, com foco em observabilidade e tratamento de erros. Recebe requisições HTTP, enriquece as mensagens e as publica em filas com prioridades diferentes, com consumidores independentes para cada fila.

## Sobre o projeto

O **QueueMaster** implementa o padrão *producer-consumer* sobre JMS: um cliente envia um JSON para o endpoint HTTP, a aplicação valida o payload, adiciona um UUID de rastreio (`messageId`) e um timestamp via DataWeave e publica a mensagem em **duas filas** — uma de alta prioridade e outra de baixa prioridade — cada uma com seus próprios consumidores.

Principais características:

- **Tratamento de erros** — escopo try-catch nos fluxos críticos, com resposta de erro estruturada.
- **Rastreabilidade** — UUID único (`messageId`) por mensagem, propagado nos logs.
- **Filas com prioridade** — Queue01 (prioridade 5, 2 consumidores) e Queue02 (prioridade 3, 1 consumidor).
- **Logs estruturados** — Log4j2 com correlação por `messageId`.
- **Resposta imediata** — o cliente recebe a confirmação HTTP assim que a mensagem é publicada.

## Arquitetura

```mermaid
graph TD
    A[Cliente HTTP] --> B[HTTP Listener :3003]
    B --> C[Validador da requisição]
    C --> D[Enriquecedor da mensagem]
    D --> E{Tratamento de erro}
    E -->|Sucesso| F[Publicador paralelo]
    E -->|Erro| G[Resposta de erro]
    F --> H[Queue01 - Alta prioridade]
    F --> I[Queue02 - Baixa prioridade]
    H --> J[Consumidor 01 x2]
    I --> K[Consumidor 02 x1]
    J --> L[Lógica de negócio 01]
    K --> M[Lógica de negócio 02]
```

### Componentes

| Componente | Função | Configuração |
| --- | --- | --- |
| HTTP Producer | Recebe requisições REST | `0.0.0.0:3003/users` |
| Message Enricher | Adiciona UUID e timestamp | DataWeave 2.0 |
| Queue01 Publisher | Alta prioridade (Priority=5) | 2 consumidores |
| Queue02 Publisher | Baixa prioridade (Priority=3) | 1 consumidor |
| Error Handler | Try-catch + logging | Escopo global |
| ActiveMQ Broker | Persistência das mensagens | `tcp://0.0.0.0:61616` |

### Fluxos

1. **`http-producer-flow`** — recebe `POST /users`, valida o JSON, enriquece a mensagem com `messageId`, `timestamp` e `source`, publica em paralelo nas duas filas e responde ao cliente.
2. **`queue01-consumer-flow`** — consome a Queue01 (prioridade 5, 2 instâncias, ACK automático), processa e registra o sucesso.
3. **`queue02-consumer-flow`** — consome a Queue02 (prioridade 3, 1 instância, ACK automático), processa e registra o sucesso.

### Padrões implementados

- Producer-Consumer
- Message Correlation (UUID por mensagem)
- Priority Queue
- Error Handling
- Dead Letter Queue (prevista como configuração futura)

## Tecnologias

| Tecnologia | Versão | Propósito |
| --- | --- | --- |
| MuleSoft Mule Runtime | 4.9.0 | Plataforma de integração |
| Apache ActiveMQ | 5.15.16 | Message broker (JMS) |
| Java | 17 | Runtime |
| Apache Maven | 3.8+ (plugin Mule 4.3.0) | Build e dependências |
| HTTP Connector | 1.10.3 | Endpoints REST |
| JMS Connector | 1.9.7 | Integração com as filas |
| Sockets Connector | 1.2.5 | Comunicação TCP/UDP |
| DataWeave | 2.0 | Transformação de dados |
| Log4j2 | — | Logs estruturados |

## Pré-requisitos

- Java 17 ou superior
- Maven 3.8 ou superior
- Anypoint Studio (para editar os fluxos Mule)
- Apache ActiveMQ rodando na porta `61616`

## Como rodar

### 1. Subir o ActiveMQ

Com Docker:

```bash
docker run -d --name activemq \
  -p 61616:61616 -p 8161:8161 \
  apache/activemq-classic:5.15.16

docker logs activemq
```

Ou com instalação local:

```bash
wget https://archive.apache.org/dist/activemq/5.15.16/apache-activemq-5.15.16-bin.tar.gz
tar -xzf apache-activemq-5.15.16-bin.tar.gz
cd apache-activemq-5.15.16
./bin/activemq start
```

### 2. Configuração da conexão

A aplicação conecta ao broker com (conforme `src/main/mule/config/global-connections.xml`):

```xml
<jms:active-mq-connection username="admin" password="<redacted>">
    <jms:factory-configuration brokerUrl="tcp://0.0.0.0:61616" />
</jms:active-mq-connection>
```

O HTTP Listener escuta em `0.0.0.0:3003`, no endpoint `/users`.

> **Atenção:** as credenciais padrão (`admin/admin`) são apenas para uso local. Para outros ambientes, troque a senha e prefira variáveis de ambiente ou propriedades seguras.

### 3. Executar a aplicação

```bash
git clone https://github.com/Benevanio/QueueMaster.git
cd QueueMaster
mvn clean compile mule:run
```

### Comandos úteis

```bash
mvn clean compile              # compila
mvn clean package              # gera o artefato
mvn test                       # testes unitários
mvn verify                     # testes de integração
mvn clean package mule:deploy  # deploy local
mvn mule:run -Dmule.debug.enable=true -Dmule.debug.port=5005  # debug
```

Para importar no Anypoint Studio: `File → Import → Anypoint Studio → Anypoint Studio Project from File System`.

## Testando

```bash
# Envio básico
curl -X POST http://localhost:3003/users \
  -H "Content-Type: application/json" \
  -d '{"name": "João Silva", "email": "joao@email.com", "age": 30}'

# Payload inválido (deve retornar erro 500 com mensagem estruturada)
curl -X POST http://localhost:3003/users \
  -H "Content-Type: text/plain" \
  -d 'invalid json data'
```

**Resposta de sucesso (200):**

```json
{
  "status": "SUCCESS",
  "message": "Message published to both queues successfully",
  "messageId": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-01-21T15:30:45.123Z"
}
```

**Resposta de erro (500):**

```json
{
  "status": "ERROR",
  "message": "Failed to publish message to queues",
  "error": "Connection refused to ActiveMQ broker",
  "timestamp": "2026-01-21T15:30:45.123Z"
}
```

## Monitoramento

- **Console do ActiveMQ:** [http://localhost:8161/admin](http://localhost:8161/admin) (usuário/senha padrão `admin`/`admin`) — filas, mensagens e consumidores em tempo real.
- **Logs:** correlação por `messageId` (Log4j2). Exemplos:
  ```bash
  grep "550e8400-e29b-41d4-a716-446655440000" logs/queuemaster.log
  tail -f logs/queuemaster.log | grep "Processing Queue"
  ```

### Solução de problemas

| Problema | Sintoma | Solução |
| --- | --- | --- |
| JMS Connection Failed | `Connection refused` | Verificar se o ActiveMQ está rodando na porta 61616 |
| HTTP 404 | `Not Found` | Verificar porta 3003 e path `/users` |
| OutOfMemory | `Heap space` | Aumentar `-Xmx` para 2 GB |
| Queue Backlog | Mensagens acumulando | Aumentar o número de consumidores |
| Lentidão | Alta latência | Verificar rede e conexões |

## Estrutura do projeto

```
QueueMaster/
├── src/main/
│   ├── mule/
│   │   ├── active-mq.xml                 # Fluxos principais (3 flows)
│   │   └── config/
│   │       └── global-connections.xml    # Configurações JMS + HTTP
│   └── resources/
│       ├── application-types.xml         # Definição de tipos de dados
│       ├── log4j2.xml                   # Configuração de logging
│       └── api/                          # Especificações de API (futuro)
├── src/test/
│   ├── java/                             # Testes unitários
│   ├── munit/                            # Testes de integração (MUnit)
│   └── resources/
│       └── log4j2-test.xml               # Logging de testes
├── pom.xml                               # Dependências Maven
├── mule-artifact.json                    # Configuração do runtime
└── exchange-docs/                        # Documentação do Exchange
```

## Como contribuir

1. Faça um fork do projeto e clone-o (`git clone https://github.com/Benevanio/QueueMaster.git`).
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade` ou `fix/correcao-bug`).
3. Siga os padrões do projeto: documentação em cada flow, testes MUnit, tratamento de erros e logs estruturados.
4. Faça commit (`git commit -m 'feat: adiciona nova funcionalidade de X'`) e push.
5. Abra um Pull Request.

## Documentação adicional

- [Documentação MuleSoft](https://docs.mulesoft.com/)
- [Documentação Apache ActiveMQ](https://activemq.apache.org/)
- [Guia do JMS Connector](https://docs.mulesoft.com/jms-connector/)

## Licença

O README original do repositório indica licença MIT (com o texto da licença incluído nele). Não há arquivo `LICENSE` na raiz do repositório — a licença formal não pôde ser confirmada por arquivo.

---

Repositório: [github.com/Benevanio/QueueMaster](https://github.com/Benevanio/QueueMaster)
