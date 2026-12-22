# ERP Integration API

**API de Integração com ERP | ERP Integration API**

[Português](#português) | [English](#english)

> **Status:** Em desenvolvimento | In development

---

# Português

## Sobre o projeto

ERP Integration API é um projeto backend de estudo que simula a integração entre uma plataforma financeira e um sistema ERP. A proposta é disponibilizar endpoints REST para envio, consulta e acompanhamento de lançamentos financeiros destinados a um ERP simulado.

O projeto aborda desafios comuns em integrações corporativas, como validação de contratos, mapeamento de dados, rastreabilidade, tratamento de erros e prevenção de envios duplicados.

Este repositório complementa o FinanceHub API e o QueueProcessor. O foco aqui é a fronteira de integração com o ERP, e não a implementação de um ERP comercial real.

## Objetivos

- Definir contratos REST para integração financeira.
- Validar e mapear lançamentos para o formato esperado pelo ERP simulado.
- Implementar envio e consulta de operações de integração.
- Registrar identificadores de correlação e status.
- Tratar falhas de comunicação e respostas inválidas.
- Prevenir duplicidade de operações.
- Persistir dados em Oracle Database.
- Criar testes automatizados para cenários de sucesso e falha.

## Tecnologias planejadas

- Python 3.13
- FastAPI
- Pydantic
- SQLAlchemy
- Oracle Database
- python-oracledb
- HTTPX para comunicação HTTP
- Pytest
- Docker e Docker Compose
- GitHub Actions

> As tecnologias e funcionalidades listadas como planejadas ainda não devem ser consideradas implementadas. O repositório será atualizado à medida que cada etapa for concluída e testada.

## Fluxo proposto

```text
FinanceHub API
      |
      v
ERP Integration API
      |
      v
Validação e mapeamento
      |
      v
ERP Adapter
      |
      v
ERP Simulado (REST API)
      |
      v
Registro do resultado e status
      |
      v
Oracle Database
```

O fluxo poderá ser adaptado para utilizar eventos do QueueProcessor quando a integração assíncrona for implementada.

## Estrutura planejada

```text
erp-integration-api/
├── app/
│   ├── api/
│   │   └── routes/
│   ├── core/
│   ├── domain/
│   │   ├── entities/
│   │   └── interfaces/
│   ├── infrastructure/
│   │   ├── database/
│   │   └── erp/
│   ├── repositories/
│   ├── schemas/
│   ├── services/
│   └── main.py
├── tests/
├── docs/
├── docker/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

A estrutura poderá evoluir conforme a implementação.

## Endpoints propostos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/integrations` | Solicitar integração de um lançamento |
| GET | `/api/v1/integrations/{integration_id}` | Consultar uma integração |
| GET | `/api/v1/integrations` | Listar integrações |
| GET | `/health` | Verificar a saúde da API |

Os endpoints são planejados e serão documentados novamente quando estiverem implementados.

## Execução

As instruções de instalação e execução serão adicionadas após a primeira versão executável da API e do ERP simulado.

A configuração local deverá utilizar variáveis de ambiente. Senhas, tokens e credenciais de banco de dados nunca devem ser versionados.

## Funcionalidades

### Planejadas

- [ ] API REST para solicitações de integração.
- [ ] Validação e mapeamento de lançamentos financeiros.
- [ ] Adaptador para comunicação com ERP simulado.
- [ ] Consulta do status de integração.
- [ ] Identificadores de correlação e rastreabilidade.
- [ ] Tratamento de timeout e erros de comunicação.
- [ ] Prevenção de operações duplicadas.
- [ ] Persistência com Oracle Database.
- [ ] Testes automatizados com Pytest.
- [ ] Documentação Swagger.
- [ ] Integração assíncrona com QueueProcessor.

## Relação com os outros projetos

- **FinanceHub API:** recebe e organiza lançamentos financeiros.
- **QueueProcessor:** demonstra publicação e consumo assíncrono de mensagens.
- **ERP Integration API:** simula o envio e acompanhamento dos lançamentos em um ERP externo.

Os três projetos formam um cenário de integração financeira distribuída, com responsabilidades separadas.

## Objetivo de aprendizado

Praticar integração entre sistemas, desenho de APIs REST, persistência relacional, tratamento de falhas e rastreabilidade em fluxos financeiros.

---

# English

## About the project

ERP Integration API is a backend learning project that simulates integration between a financial platform and an ERP system. It is designed to provide REST endpoints for submitting, querying, and tracking financial transactions sent to a simulated ERP.

The project explores common enterprise integration challenges, including contract validation, data mapping, traceability, error handling, and duplicate submission prevention.

This repository complements FinanceHub API and QueueProcessor. Its focus is the ERP integration boundary, not the implementation of a real commercial ERP.

## Goals

- Define REST contracts for financial integration.
- Validate and map transactions to the simulated ERP format.
- Implement integration submission and tracking endpoints.
- Record correlation identifiers and integration statuses.
- Handle communication failures and invalid responses.
- Prevent duplicate operations.
- Persist data in Oracle Database.
- Add automated tests for success and failure scenarios.

## Planned technologies

- Python 3.13
- FastAPI
- Pydantic
- SQLAlchemy
- Oracle Database
- python-oracledb
- HTTPX for HTTP communication
- Pytest
- Docker and Docker Compose
- GitHub Actions

> Technologies and features marked as planned are not yet implemented. This repository will be updated as each feature is completed and tested.

## Proposed workflow

```text
FinanceHub API
      |
      v
ERP Integration API
      |
      v
Validation and mapping
      |
      v
ERP Adapter
      |
      v
Simulated ERP (REST API)
      |
      v
Store result and status
      |
      v
Oracle Database
```

The workflow may be extended to consume events from QueueProcessor when asynchronous integration is implemented.

## Planned project structure

```text
erp-integration-api/
├── app/
│   ├── api/
│   │   └── routes/
│   ├── core/
│   ├── domain/
│   │   ├── entities/
│   │   └── interfaces/
│   ├── infrastructure/
│   │   ├── database/
│   │   └── erp/
│   ├── repositories/
│   ├── schemas/
│   ├── services/
│   └── main.py
├── tests/
├── docs/
├── docker/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

The structure may evolve as implementation progresses.

## Proposed endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/integrations` | Submit a transaction for integration |
| GET | `/api/v1/integrations/{integration_id}` | Retrieve an integration |
| GET | `/api/v1/integrations` | List integrations |
| GET | `/health` | Check API health |

These endpoints are planned and will be documented again once implemented.

## Running the project

Installation and execution instructions will be added after the first runnable API version and simulated ERP are available.

Local configuration will use environment variables. Database passwords, tokens, and credentials must never be committed to this repository.

## Features

### Planned

- [ ] REST API for integration requests.
- [ ] Financial transaction validation and mapping.
- [ ] Adapter for communication with a simulated ERP.
- [ ] Integration status lookup.
- [ ] Correlation identifiers and traceability.
- [ ] Timeout and communication error handling.
- [ ] Duplicate operation prevention.
- [ ] Oracle Database persistence.
- [ ] Automated tests with Pytest.
- [ ] Swagger documentation.
- [ ] Asynchronous integration with QueueProcessor.

## Relationship with the other projects

- **FinanceHub API:** receives and organizes financial transactions.
- **QueueProcessor:** demonstrates asynchronous message publishing and consumption.
- **ERP Integration API:** simulates sending transactions to and tracking them in an external ERP.

Together, the three projects form a distributed financial integration scenario with clearly separated responsibilities.

## Learning goals

Practice system integration, REST API design, relational persistence, failure handling, and traceability in financial workflows.

---

**Author:** Luciano Ferreira

**GitHub:** [LucianoSF1992](https://github.com/LucianoSF1992)
