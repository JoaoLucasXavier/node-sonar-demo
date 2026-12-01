# Node Sonar Demo

![Node.js](https://img.shields.io/badge/Node.js-16.x-339933?logo=nodedotjs&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-28-C21325?logo=jest&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-Quality%20Gate-F3702A?logo=sonarcloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)

Projeto de demonstração de como integrar a **análise estática de código e a cobertura de testes** de um projeto JavaScript/Node.js ao **SonarCloud**, de forma automatizada com **GitHub Actions**.

A cada Pull Request a pipeline instala as dependências, roda os testes com **Jest** gerando o relatório de cobertura (`lcov`) e envia o resultado para o SonarCloud, que avalia bugs, code smells, vulnerabilidades, duplicação e cobertura com base no **Quality Gate** do projeto.

## O que o projeto demonstra

- **Testes unitários com cobertura** usando Jest (`jest --coverage`).
- **Análise de qualidade de código** com SonarCloud (SonarQube na nuvem).
- **Envio do relatório de cobertura** (`coverage/lcov.info`) para o Sonar.
- **Pipeline de CI** no GitHub Actions disparada em Pull Requests para a branch `development`.
- Configuração do scanner pelo arquivo [sonar-project.properties](sonar-project.properties), separando código-fonte e testes.

## Fluxo da pipeline

```
Pull Request -> development
        │
        ▼
 Checkout ─► Setup Node 16 ─► npm install ─► npm test (Jest + coverage) ─► SonarCloud Scan
                                                                              │
                                                                              ▼
                                                                Quality Gate e comentário no PR
```

A definição completa está em [.github/workflows/ci.yml](.github/workflows/ci.yml).

## Estrutura

```
.
├── .github/workflows/ci.yml   # Pipeline: testes + SonarCloud
├── sonar-project.properties   # Configuração do Sonar Scanner
├── package.json
└── src
    ├── sum.js                 # Código analisado
    └── sum.test.js            # Teste unitário (Jest)
```

## Como executar localmente

### Pré-requisitos

- [Node.js 16+](https://nodejs.org/)

### Passos

```bash
git clone https://github.com/JoaoLucasXavier/node-sonar-demo.git
cd node-sonar-demo

npm install

# Roda os testes e gera o relatório de cobertura em ./coverage
npm test
```

O relatório HTML de cobertura fica em `coverage/lcov-report/index.html`.

### Rodando a análise do Sonar manualmente (opcional)

Com um token do SonarCloud (ou de um SonarQube local) em mãos:

```bash
npx sonar-scanner \
  -Dsonar.host.url=https://sonarcloud.io \
  -Dsonar.login=SEU_SONAR_TOKEN
```

## Configurando no seu fork

1. Faça login no [SonarCloud](https://sonarcloud.io/) com sua conta do GitHub e importe o repositório.
2. Atualize `sonar.projectKey` e `sonar.organization` em `sonar-project.properties` com os valores do seu projeto.
3. Em **Settings > Secrets and variables > Actions** do GitHub, crie o secret `SONAR_TOKEN` com o token gerado no SonarCloud.
4. Abra um Pull Request para a branch `development`. O resultado da análise aparece no próprio PR e no painel do SonarCloud.

## Tecnologias

- Node.js
- Jest
- SonarCloud / Sonar Scanner
- GitHub Actions

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
