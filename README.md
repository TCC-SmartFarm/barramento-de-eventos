# Documentação do Barramento de Eventos
Esta documentação descreve a implementação da camada de mensageria utilizando Go e RabbitMQ (AMQP 0-9-1). A arquitetura é baseada em eventos e utiliza uma Topic Exchange para roteamento inteligente de dados de sensores.

O barramento separa a recepção dos dados (ingestão) do armazenamento persistente (banco de dados): picos de tráfego ou instabilidades na nuvem não causam perda de telemetria, porque as leituras esperam na fila até serem processadas.

## 1. Infraestrutura (RabbitMQ via Docker)
O RabbitMQ atua como o Message Broker central. Ele é executado via Docker para garantir isolamento e facilidade de deploy.

#### Arquivo: `docker-compose.yml`

```YAML
services:
  rabbitmq:
    image: rabbitmq:3-management
    container_name: maua-rabbitmq
    ports:
      - "5672:5672"   # Porta de dados AMQP
      - "15672:15672" # Porta do Painel de Gerenciamento HTTP
    environment:
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: admin
```

## 2. Topologia (Config Rabbit)
O serviço `config_rabbit.go` declara a topologia no RabbitMQ: a exchange, as filas e as regras de ligação (bindings).

| Elemento | Valor |
| --- | --- |
| Exchange | `telemetria_exchange`, tipo `topic`, durável |
| Routing key publicada | `device.<userId>.<devEUI>` (pelo [mqtt-sub](https://github.com/TCC-SmartFarm/mqtt-sub)) |
| Fila `fila_influx` | durável, binding `device.#`, consumida pelo [influx-connector](https://github.com/TCC-SmartFarm/influx-connector) |
| Fila `fila_cache` | durável, binding `device.#`, consumida pelo [cache-service](https://github.com/TCC-SmartFarm/cache-service) |

## 3. Fluxo lógico
1. **Ingestão:** o `mqtt-sub` recebe o uplink do sensor, identifica o dono (`userId`) e publica a leitura na `telemetria_exchange`, "etiquetada" com a routing key `device.<userId>.<devEUI>`.
2. **Roteamento:** a exchange compara a routing key com os bindings; como as duas filas escutam `device.#`, cada leitura é entregue a **ambas**.
3. **Consumo:** cada fila tem um único consumidor, que processa o dado de forma independente do outro:
   - `fila_influx` ⮕ persistência histórica no InfluxDB Cloud;
   - `fila_cache` ⮕ últimas leituras no Redis, para a API responder rápido.
4. **Confirmação (ack):** os consumidores confirmam a mensagem só depois de processá-la. Se o consumidor estiver fora do ar, as leituras ficam retidas na fila durável até ele voltar.

As filas são duráveis: antes, o cache-service usava uma fila temporária gerada pelo RabbitMQ (`amq.gen-XXXX`) e perdia as leituras enquanto reiniciava.

## Como Executar

### Pré-requisitos
- Docker e Docker Compose instalados.

### Passo a passo
Subir o broker:
```Bash
docker compose up -d
```

Declarar a topologia:
```Bash
go run config_rabbit.go
```

Na pilha completa (repositório [backend](https://github.com/TCC-SmartFarm/backend)), o serviço `config-rabbit` roda essa configuração automaticamente.

-------------

#### Justificativa da arquitetura de mais de uma fila para o TCC
A escolha desta arquitetura baseia-se no princípio do Desacoplamento. Ao utilizar um Broker de Mensagens, garantimos que o sistema seja Resiliente: caso o serviço de banco de dados sofra uma interrupção ou latência na nuvem, as mensagens ficarão retidas com segurança na fila_influx, sem interromper o fluxo de dados para o cache e, por consequência, para o dashboard do usuário.

#### Justificativa do por que escolhi o rabbit
O RabbitMQ foi selecionado como o mediador central (Message Broker) devido à sua implementação robusta do protocolo AMQP 0-9-1, que oferece garantias de entrega superiores a protocolos de comunicação direta (como HTTP). Em um cenário de Smart Farming, onde a conectividade no campo pode ser instável, o RabbitMQ atua como um pulmão para o sistema: as mensagens enviadas pelos sensores ficam na fila até que os consumidores (Bancos de Dados ou Cache) confirmem o processamento através de um Acknowledgment (ACK). Essa característica elimina o acoplamento temporal entre os serviços; ou seja, o sensor não precisa que o banco de dados esteja online no exato momento da leitura. Além disso, o motor de roteamento por tópicos (Topic Exchange) permite que o sistema escale horizontalmente, distribuindo a mesma informação para múltiplos destinos de forma seletiva.
