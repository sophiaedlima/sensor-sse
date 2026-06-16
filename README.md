# Sensor SSE - Monitor de Temperatura em Tempo Real

**Aluno:** Sophia Eduarda Lima 20242012000377


---

## Domínio escolhido

Sistema de monitoramento de sensores de temperatura em tempo real.
O domínio foi escolhido por demonstrar de forma clara a vantagem do SSE:
dados gerados continuamente pelo servidor (leituras de sensores) são
entregues ao cliente instantaneamente, sem que o navegador precise
fazer nenhuma requisição adicional após a conexão inicial.

---

## Como executar

### Requisitos
- Java 17 ou superior
- Maven (já incluído via mvnw)

### Passos

1. Abra o terminal na pasta do projeto
2. Execute o comando: mvnw.cmd spring-boot:run
3. Acesse no navegador: http://localhost:8080

---

## Endpoints

| Método | URL | Descrição |
|--------|-----|-----------|
| GET | `/api/sensores/stream` | Stream SSE com leituras dos sensores |
| GET | `/` | Página HTML do monitor |

---

## Como o projeto demonstra a vantagem do SSE

O SSE estabelece uma única conexão HTTP persistente entre o navegador
e o servidor. Após essa conexão, o servidor envia leituras de temperatura
dos sensores (sala, server e externo) a cada 2 segundos, sem que o
cliente precise solicitar. Isso elimina o tráfego desnecessário do
polling tradicional, reduz a latência e economiza recursos do servidor.
A página exibe o total de eventos recebidos e o status da conexão em
tempo real, evidenciando o comportamento do protocolo SSE.