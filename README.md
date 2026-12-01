# QA SwagLabs Shopping — Testes Funcionais Manuais

## Sobre o projeto

Projeto de QA voltado ao planejamento, documentação e execução de testes funcionais manuais na plataforma [SwagLabs](https://www.saucedemo.com/).

O objetivo é validar funcionalidades essenciais da aplicação, identificando possíveis falhas e verificando se os comportamentos estão de acordo com os critérios de aceitação definidos.

## Objetivos dos testes

- Validar o acesso ao sistema com credenciais válidas.
- Verificar o tratamento de credenciais inválidas.
- Validar a inclusão de produtos no carrinho.
- Conferir a atualização do indicador e o conteúdo do carrinho.

## Ferramentas utilizadas

- **Jira:** gerenciamento do projeto e histórias de usuário.
- **Zephyr Scale:** criação e gerenciamento dos casos de teste, ciclos e execuções.
- **Git e GitHub:** versionamento e documentação do projeto.
- **Google Chrome:** navegador utilizado nos testes.

## Escopo dos testes

| Código | Caso de teste | Tipo |
|---|---|---|
| QAS-T1 | Login com credenciais válidas | Step-by-Step |
| QAS-T2 | Login com credenciais inválidas | Step-by-Step |
| QAS-T3 | Login com credenciais válidas | BDD |
| QAS-T4 | Adicionar produto ao carrinho | BDD |

## Ciclo de testes

- **Ciclo:** QAS-R1 — Ciclo de Testes Funcionais — SwagLabs
- **Abordagem:** testes funcionais manuais.
- **Técnicas:** Step-by-Step e BDD (Gherkin).

## Documentação do projeto

### Planejamento e requisitos

- [Plano de Testes](docs/plano_de_testes_swagLabs.pdf)
- [História de Usuário — Login](docs/historia-1-login-no-sistema.pdf)
- [História de Usuário — Adicionar produto ao carrinho](docs/historia-2-adicionar-produto-ao-carrinho.pdf)
- [Mapa Mental — Login](docs/mind-map-login.pdf)
- [Fluxo de Trabalho e Ciclo de Vida de Bugs](docs/fluxo-de-trabalho-e-bugs.pdf)

### Casos de teste

- [Casos Step-by-Step](docs/casos-de-teste/casos-step-by-step.pdf)
- [Casos BDD (Gherkin)](docs/casos-de-teste/casos-bdd.pdf)

### Evidências de execução

- [Login com sucesso](evidencias/login-sucesso/login-sucesso-swaglabs.pdf)
- [Login com credenciais inválidas](evidencias/login-falha/login-falha-swaglabs.pdf)
- [Adição de produto ao carrinho](evidencias/carrinho/carrinho.pdf)

## Estrutura do repositório

```text
qa-swaglabs-testes-funcionais/
├── docs/
│   ├── casos-de-teste/
│   │   ├── casos-bdd.pdf
│   │   └── casos-step-by-step.pdf
│   ├── fluxo-de-trabalho-e-bugs.pdf
│   ├── historia-1-login-no-sistema.pdf
│   ├── historia-2-adicionar-produto-ao-carrinho.pdf
│   ├── mind-map-login.pdf
│   └── plano_de_testes_swagLabs.pdf
└── evidencias/
    ├── carrinho/
    ├── login-falha/
    └── login-sucesso/
```

## Evidências

O diretório `evidencias` contém registros das execuções dos cenários de login e inclusão de produtos no carrinho.

## Resultados

Os quatro casos de teste foram executados manualmente na plataforma SwagLabs, com os resultados registrados no Zephyr Scale.

## Considerações finais

Este projeto demonstra a aplicação prática de conceitos de Quality Assurance (QA), incluindo planejamento de testes, escrita de histórias de usuário, elaboração de casos de teste, execução manual, registro de resultados e organização de evidências.