# Olá, eu sou o Bruno 👋

**Desenvolvedor Java** em São Paulo. Crio sistemas de ponta a ponta: microsserviços em Spring Boot, integração por eventos com Kafka e AWS, e interfaces em **Angular**.

🟢 **Aberto a oportunidades como Desenvolvedor Java Júnior/Pleno.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bruno_Oliveira-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/bruno-oliveira-ab03461a4/)

## 🏦 Projeto em destaque: [MyBank](https://github.com/OliverBR1/mybank)

[![CI](https://github.com/OliverBR1/mybank/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OliverBR1/mybank/actions/workflows/ci.yml)

Banco digital de estudo, com dinheiro fictício: cadastro, login, transferências, extrato e aviso por e-mail.

- **Transferências seguras:** saldos, lançamentos e evento são gravados na mesma transação. Uma chave de idempotência impede que um clique duplo mova o dinheiro duas vezes.
- **Eventos que não se perdem:** o padrão Outbox publica no SNS, que entrega por SQS, com fila de mensagens mortas (DLQ) para as falhas.
- **Login fora do navegador:** o gateway guarda os tokens do Keycloak em sessões no Redis, e o JavaScript da página nunca os vê.
- **Arquitetura hexagonal** verificada por testes com ArchUnit, e integração testada com Testcontainers.

`Java 21` `Spring Boot` `Spring Cloud Gateway` `Angular` `PostgreSQL` `Redis` `Keycloak` `AWS Lambda, SNS e SQS (emulados localmente)` `Terraform` `GitHub Actions`

## 📌 Outros projetos

| Projeto | O que mostra | Tecnologias |
|---|---|---|
| [Order-Service](https://github.com/OliverBR1/Order-Service) | Pedidos processados por eventos, com novas tentativas automáticas, limite de requisições e métricas | Kafka, Kafka Streams, PostgreSQL, Prometheus |
| [safenotes](https://github.com/OliverBR1/safenotes) | Autenticação JWT com refresh token rotativo: reusar um token antigo derruba a sessão | Spring Security, OAuth2, PostgreSQL |
| [ticketflow-keycloak](https://github.com/OliverBR1/ticketflow-keycloak) | API de chamados em que cada pessoa só faz o que os scopes do seu token permitem | Keycloak, OpenID Connect, PostgreSQL |
| [rag-spring-ai](https://github.com/OliverBR1/rag-spring-ai) | Recomendação de passeios com IA, a partir do catálogo e do histórico do cliente (RAG) | Spring AI, Gemini, pgvector |
| [orderworkerms](https://github.com/OliverBR1/orderworkerms) | Consumidor de filas testado de ponta a ponta em contêineres | SQS, LocalStack, Testcontainers |

## 🛠️ Tecnologias

| Área | Ferramentas |
|---|---|
| **Back-end** | Java, Spring Boot, Spring Security, Spring Data JPA, Spring Cloud |
| **Mensageria** | Kafka, RabbitMQ, SQS, SNS |
| **Bancos de dados** | PostgreSQL, MySQL, MongoDB, Redis |
| **Cloud e DevOps** | AWS (EC2, S3, Lambda), Docker, Terraform, GitHub Actions, Jenkins |
| **Testes** | JUnit, Mockito, Testcontainers, ArchUnit |
| **Front-end** | Angular, TypeScript |

## 📫 Contato

Tem uma vaga ou quer conversar sobre tecnologia? Me chame no [LinkedIn](https://www.linkedin.com/in/bruno-oliveira-ab03461a4/).
