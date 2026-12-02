# QA SwagLabs Shopping — Testes Funcionais Manuais

<p align="center">
  <img src="assets/capa.webp" alt="QA SwagLabs Shopping" width="850">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/QA-Testes%20Manuais-blue">
  <img src="https://img.shields.io/badge/Jira-Gerenciamento-0052CC">
  <img src="https://img.shields.io/badge/Zephyr%20Scale-Testes-6554C0">
  <img src="https://img.shields.io/badge/Confluence-Documentação-1868DB">
  <img src="https://img.shields.io/badge/Status-Concluído-success">
</p>

<p align="center">
  <strong>Planejamento, documentação e execução de testes funcionais manuais na plataforma SwagLabs.</strong>
</p>

---

## Sobre o projeto

Este projeto de **Quality Assurance (QA)** foi desenvolvido com foco na validação de funcionalidades essenciais da plataforma [SwagLabs](https://www.saucedemo.com/), utilizando testes funcionais manuais.

O trabalho contempla desde a identificação dos requisitos e elaboração das histórias de usuário até o planejamento, criação, execução e documentação dos casos de teste.

A gestão das atividades foi realizada no Jira, os testes foram organizados e executados com Zephyr Scale, e a documentação complementar foi centralizada no Confluence.

## Objetivos

- Validar o acesso ao sistema com credenciais válidas.
- Verificar o tratamento de credenciais inválidas.
- Validar a inclusão de produtos no carrinho.
- Conferir a atualização do indicador de quantidade de itens.
- Verificar se os produtos adicionados são exibidos corretamente no carrinho.

## Ferramentas e tecnologias

| Ferramenta    | Aplicação no projeto                                        |
| ------------- | ----------------------------------------------------------- |
| Jira          | Gerenciamento do projeto, requisitos e histórias de usuário |
| Zephyr Scale  | Criação, organização e execução dos casos de teste          |
| Confluence    | Documentação e centralização das informações do projeto     |
| Git           | Versionamento dos arquivos                                  |
| GitHub        | Hospedagem do repositório e compartilhamento dos artefatos  |
| Google Chrome | Navegador utilizado na execução dos testes                  |

## Escopo dos testes

Foram definidos cenários para validar os seguintes comportamentos da aplicação:

- Autenticação com credenciais válidas.
- Tratamento de tentativas de login com credenciais inválidas.
- Adição de produtos ao carrinho de compras.
- Atualização do indicador de quantidade de itens.
- Exibição dos produtos adicionados no carrinho.

### Casos de teste

Foram elaborados quatro casos de teste utilizando as técnicas Step-by-Step e BDD (Behavior-Driven Development).

| ID     | Cenário de teste                | Técnica      |
| ------ | ------------------------------- | ------------ |
| QAS-T1 | Login com credenciais válidas   | Step-by-Step |
| QAS-T2 | Login com credenciais inválidas | Step-by-Step |
| QAS-T3 | Login com credenciais válidas   | BDD          |
| QAS-T4 | Adicionar produto ao carrinho   | BDD          |

## Planejamento e execução

O gerenciamento do projeto e dos testes foi organizado da seguinte forma:

- **Projeto Jira:** QA SwagLabs Shopping (QAS).
- **Ciclo de testes:** QAS-R1 — Ciclo de Testes Funcionais — SwagLabs.
- **Tipo de teste:** Funcional manual.
- **Técnicas utilizadas:** Step-by-Step e BDD (Gherkin).
- **Gerenciamento das execuções:** Zephyr Scale.

### Gerenciamento do projeto — Jira

O Jira foi utilizado para organizar as histórias de usuário, requisitos e atividades relacionadas ao projeto.

<!-- IMAGEM 1: inserir captura do Jira mostrando o projeto e as histórias de usuário -->

<p align="center">   <img src="/assets/jira-projeto.png" alt="Gerenciamento do projeto no Jira" width="850"> </p>

### Gerenciamento e execução — Zephyr Scale

O Zephyr Scale foi utilizado para estruturar os casos de teste, organizar o ciclo de execução e registrar os resultados obtidos.

<!-- IMAGEM 2: inserir captura do Zephyr Scale mostrando os casos de teste e resultados -->

<p align="center">   <img src="assets/zephyr-testes.png" alt="Casos de teste e execução no Zephyr Scale" width="850"> </p>

## Resultados dos testes

Os quatro casos de teste foram executados manualmente na plataforma SwagLabs.

| ID     | Cenário                             | Resultado |
| ------ | ----------------------------------- | --------- |
| QAS-T1 | Login com credenciais válidas       | Aprovado  |
| QAS-T2 | Login com credenciais inválidas     | Aprovado  |
| QAS-T3 | Login com credenciais válidas (BDD) | Aprovado  |
| QAS-T4 | Adicionar produto ao carrinho       | Aprovado  |

**Resumo da execução:**

- Total de casos executados: 4.
- Aprovados: 4.
- Reprovados: 0.

Os resultados foram registrados no Zephyr Scale.

## Evidências dos testes

As capturas abaixo demonstram os principais cenários validados durante a execução.

### Login com credenciais válidas

<!-- IMAGEM 3: inserir captura da aplicação após login realizado com sucesso -->

<p align="center">   <img src="assets/login-swaglabs.png" alt="Login realizado com sucesso na SwagLabs" width="750"> </p>

### Login com credenciais inválidas

<!-- IMAGEM 4: inserir captura da mensagem de erro após tentativa de login inválida -->

<p align="center">   <img src="assets/login-falha.png" alt="Mensagem de erro no login da SwagLabs" width="750"> </p>

### Adição de produto ao carrinho

<!-- IMAGEM 5: inserir captura do carrinho com o produto adicionado -->

<p align="center">   <img src="assets/carrinho-swaglabs.png" alt="Produto adicionado ao carrinho da SwagLabs" width="750"> </p>

## Documentação do projeto — Confluence

A documentação complementar foi organizada no Confluence, em um espaço dedicado ao projeto QA SwagLabs Shopping.

O espaço reúne:

- Visão geral do projeto.
- Requisitos e histórias de usuário.
- Planejamento de testes funcionais.
- Casos de teste Step-by-Step e BDD.
- Execução, resultados e evidências.
- Gerenciamento de defeitos e ciclo de vida de bugs.
- Documentação complementar e repositório.

<!-- IMAGEM 6: inserir captura da árvore de páginas do espaço Confluence -->

<p align="center">   <img src="assets/confluence-documentacao.png" alt="Organização da documentação no Confluence" width="150"> </p>

**Acesso à documentação:** [QA SwagLabs Shopping — Confluence](https://ardesouza.atlassian.net/wiki/x/sQAT)

## Documentação e artefatos

Os documentos produzidos durante o projeto estão disponíveis no repositório.

### Planejamento e requisitos

- [Plano de Testes](docs/plano_de_testes_swagLabs.pdf)
- [História de Usuário — Login](docs/historia-1-login-no-sistema.pdf)
- [História de Usuário — Adicionar produto ao carrinho](docs/historia-2-adicionar-produto-ao-carrinho.pdf)
- [Mapa Mental — Login](docs/mind-map-login.pdf)
- [Fluxo de Trabalho e Ciclo de Vida de Bugs](docs/fluxo-de-trabalho-e-bugs.pdf)

### Casos de teste

- [Casos de Teste — Step-by-Step](docs/casos-de-teste/casos-step-by-step.pdf)
- [Casos de Teste — BDD (Gherkin)](docs/casos-de-teste/casos-bdd.pdf)

### Evidências em PDF

- [Login com sucesso](evidencias/login-sucesso/login-sucesso-swaglabs.pdf)
- [Login com credenciais inválidas](evidencias/login-falha/login-falha-swaglabs.pdf)
- [Adição de produto ao carrinho](evidencias/carrinho/carrinho.pdf)

## Estrutura do repositório

```text
qa-swaglabs-testes-funcionais/
├── assets/
│   ├── capa.png
│   ├── jira-projeto.png
│   ├── zephyr-testes.png
│   ├── login-swaglabs.png
│   ├── login-falha.png
│   ├── carrinho-swaglabs.png
│   └── confluence-documentacao.png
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

## Práticas de Quality Assurance aplicadas

- Organização e planejamento de testes funcionais.
- Análise de requisitos e elaboração de histórias de usuário.
- Definição de critérios de aceitação.
- Elaboração de casos de teste com Step-by-Step e BDD.
- Gerenciamento de testes com Jira e Zephyr Scale.
- Execução manual e registro de resultados.
- Documentação de evidências.
- Centralização da documentação no Confluence.
- Versionamento e publicação de artefatos com Git e GitHub.

## Considerações finais

O projeto demonstra a aplicação prática de um fluxo de trabalho em Quality Assurance, abrangendo planejamento, documentação, elaboração de casos de teste, execução manual e registro dos resultados.

A integração entre Jira, Zephyr Scale, Confluence e GitHub permitiu organizar as atividades e manter os artefatos do projeto documentados e acessíveis.

---

<p align="center">   <strong>QA SwagLabs Shopping</strong><br>   Projeto de testes funcionais manuais. </p>
