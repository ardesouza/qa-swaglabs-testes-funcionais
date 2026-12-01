# QA SwagLabs Shopping — Testes Funcionais Manuais

## Sobre o projeto

Projeto de **Quality Assurance (QA)** com foco no planejamento, documentação e execução de testes funcionais manuais na plataforma [SwagLabs](https://www.saucedemo.com/).

O objetivo é validar funcionalidades essenciais da aplicação, verificar se os comportamentos estão de acordo com os requisitos definidos e registrar os resultados das execuções.

## Objetivos

- Validar o acesso ao sistema com credenciais válidas.
- Verificar o tratamento de credenciais inválidas.
- Validar a inclusão de produtos no carrinho.
- Conferir a atualização do indicador de quantidade de itens.
- Verificar se os produtos adicionados são exibidos corretamente no carrinho.

## Ferramentas e tecnologias

| Ferramenta | Aplicação no projeto |
|---|---|
| Jira | Gerenciamento do projeto e histórias de usuário |
| Zephyr Scale | Criação e gerenciamento dos casos de teste, ciclos e execuções |
| Confluence | Documentação e centralização das informações do projeto |
| Git | Versionamento dos arquivos |
| GitHub | Hospedagem do repositório e documentação |
| Google Chrome | Navegador utilizado nos testes |

## Escopo dos testes

Foram elaborados quatro casos de teste, utilizando duas abordagens de documentação:

| ID | Cenário de teste | Técnica |
|---|---|---|
| QAS-T1 | Login com credenciais válidas | Step-by-Step |
| QAS-T2 | Login com credenciais inválidas | Step-by-Step |
| QAS-T3 | Login com credenciais válidas | BDD |
| QAS-T4 | Adicionar produto ao carrinho | BDD |

## Planejamento e execução

- **Projeto Jira:** QA SwagLabs Shopping (QAS)
- **Ciclo de testes:** QAS-R1 — Ciclo de Testes Funcionais — SwagLabs
- **Tipo de teste:** Funcional manual
- **Técnicas utilizadas:** Step-by-Step e BDD (Gherkin)
- **Gerenciamento das execuções:** Zephyr Scale

## Documentação complementar — Confluence

A documentação do projeto também foi organizada no Confluence, reunindo informações e artefatos em um espaço dedicado ao QA SwagLabs Shopping.

O espaço contempla:

- Visão geral do projeto.
- Requisitos e histórias de usuário.
- Planejamento de testes funcionais.
- Casos de teste — Step-by-Step e BDD.
- Execução, resultados e evidências.
- Gerenciamento de defeitos e ciclo de vida de bugs.
- Documentação complementar e repositório.

**Espaço Confluence:** [QA SwagLabs Shopping](https://ardesouza.atlassian.net/wiki/x/sQAT)

## Resultados dos testes

Os quatro casos de teste foram executados manualmente na plataforma SwagLabs.

| ID | Cenário | Resultado |
|---|---|---|
| QAS-T1 | Login com credenciais válidas | Aprovado |
| QAS-T2 | Login com credenciais inválidas | Aprovado |
| QAS-T3 | Login com credenciais válidas (BDD) | Aprovado |
| QAS-T4 | Adicionar produto ao carrinho | Aprovado |

**Resumo da execução:**

- Total de casos executados: 4
- Aprovados: 4
- Reprovados: 0

Os resultados foram registrados no Zephyr Scale.

## Documentação do projeto

### Planejamento e requisitos

- [Plano de Testes](docs/plano_de_testes_swagLabs.pdf)
- [História de Usuário — Login](docs/historia-1-login-no-sistema.pdf)
- [História de Usuário — Adicionar produto ao carrinho](docs/historia-2-adicionar-produto-ao-carrinho.pdf)
- [Mapa Mental — Login](docs/mind-map-login.pdf)
- [Fluxo de Trabalho e Ciclo de Vida de Bugs](docs/fluxo-de-trabalho-e-bugs.pdf)

### Casos de teste

- [Casos de Teste — Step-by-Step](docs/casos-de-teste/casos-step-by-step.pdf)
- [Casos de Teste — BDD (Gherkin)](docs/casos-de-teste/casos-bdd.pdf)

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
├── evidencias/
│   ├── carrinho/
│   │   └── carrinho.pdf
│   ├── login-falha/
│   │   └── login-falha-swaglabs.pdf
│   └── login-sucesso/
│       └── login-sucesso-swaglabs.pdf
└── README.md
```

## Tecnologias e práticas aplicadas

Durante o desenvolvimento deste projeto, foram aplicados conceitos e práticas de QA, incluindo:

- Organização e planejamento de testes funcionais.
- Escrita de histórias de usuário e critérios de aceitação.
- Elaboração de casos de teste com Step-by-Step e BDD.
- Gerenciamento de testes com Jira e Zephyr Scale.
- Execução manual e registro de resultados.
- Documentação de evidências.
- Versionamento e publicação de projetos com Git e GitHub.

## Considerações finais

O projeto demonstra um fluxo prático de trabalho em Quality Assurance, desde o planejamento e a elaboração dos casos de teste até a execução, documentação e registro dos resultados.

O repositório reúne os artefatos produzidos, permitindo acompanhar a organização e a aplicação das atividades de testes funcionais manuais.