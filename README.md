# 🚀 Trabalho de Conclusão da Disciplina – Integração Contínua Para Automação de testes

Projeto acadêmico que demonstra uma **pipeline de Integração Contínua (CI)** completa usando
**GitHub Actions**. A aplicação é um módulo simples de **gerenciamento de biblioteca**, e a
pipeline executa os testes automatizados, gera um relatório de execução e o disponibiliza na
própria pipeline.

---

## 🎯 Objetivo

Desenvolver uma pipeline de integração contínua com GitHub Actions para um projeto com testes
automatizados, contemplando:

- Execução automática por **push**.
- Execução **manual** (sob demanda).
- Execução **agendada** (schedule).
- **Geração** de relatório de testes.
- **Armazenamento/publicação** do relatório na pipeline.
- **README** explicando a solução e os conceitos utilizados.

---

## 📋 Requisitos

- Trabalho individual.
- Utilizar GitHub Actions.
- Pipeline executando com sucesso.
- Testes automatizados executando com sucesso.
- Relatório de execução armazenado na pipeline.
- Aplicação correta dos conceitos estudados.
- Uso adequado das ferramentas escolhidas.
- Documentação completa no README.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia        | Função                                                          |
|-------------------|----------------------------------------------------------------|
| **Node.js**       | Ambiente de execução do JavaScript.                            |
| **JavaScript (ES Modules)** | Linguagem da aplicação e dos testes.                  |
| **GitHub Actions**| Orquestração da pipeline de CI/CD.                            |
| **Mocha**         | Framework de testes.                                          |
| **node:assert**   | Biblioteca de asserções nativa do Node usada nos testes.     |
| **Mochawesome**   | *Reporter* que gera o relatório de testes em HTML e JSON.    |

---

## 📂 Estrutura do Projeto

```
aula-06/
├── .github/
│   └── workflows/
│       └── ci.yml                      # Definição da pipeline de CI
├── src/
│   └── gerenciarBiblioteca.js          # Código da aplicação
├── test/
│   └── gerenciarBiblioteca.test.js     # Testes automatizados (Mocha)
├── mochawesome-report/                 # Relatório gerado pelos testes
├── .gitignore
├── package.json
└── README.md
```

---

## ⚙️ Instalação

### Clonar o repositório

```bash
git clone https://github.com/BHRuaro/pgats-tcd-integracao-continua.git
```

### Acessar o projeto

```bash
cd aula-06
```

### Instalar as dependências

```bash
npm install
```

---

## ▶️ Execução Local

### Executar os testes (saída no terminal)

```bash
npm test
```

### Executar os testes gerando o relatório

```bash
npm run test:report
```

Após o comando acima, abra o arquivo `mochawesome-report/mochawesome.html` no navegador.

> Scripts definidos no `package.json`:
> ```json
> "scripts": {
>   "test": "mocha \"test/**/*.test.js\"",
>   "test:report": "mocha \"test/**/*.test.js\" --reporter mochawesome"
> }
> ```

---

## 🧪 Testes Automatizados

Os testes utilizam o **Mocha** com a biblioteca de asserções nativa `node:assert`. Eles validam
a função `buscarTituloDoLivroPorID`, cobrindo os principais cenários:

- ID válido retorna o título correto do livro.
- ID inexistente retorna uma mensagem de "não encontrado".
- ID não informado lança um erro.
- ID nulo lança um erro.
- ID igual a zero lança um erro.

---

## 📊 Relatórios de Testes

O relatório é gerado pelo **Mochawesome** em formato HTML e JSON, dentro da pasta
`mochawesome-report/`. Ele apresenta de forma visual quais testes passaram, falharam e o tempo
de execução.

```bash
npm run test:report
```

<!-- 📸 PRINT: cole aqui a imagem do relatório Mochawesome aberto no navegador -->
<!-- ![Relatório Mochawesome](docs/relatorio-mochawesome.png) -->

---

## 🔄 Pipeline de Integração Contínua

A pipeline é definida em `.github/workflows/ci.yml`. Ela é disparada por **três eventos**:

| Gatilho      | Configuração         | Descrição                                                       |
|--------------|----------------------|-----------------------------------------------------------------|
| **Push**     | `push`               | Executa automaticamente a cada push em qualquer branch.         |
| **Manual**   | `workflow_dispatch`  | Permite rodar a pipeline pelo botão *Run workflow*.             |
| **Agendado** | `schedule` (cron)    | Executa todo dia às `12:00 UTC` (09:00 no horário de Brasília). |

### Fluxo da pipeline

1. **Checkout** do código no runner.
2. **Configuração** do Node.js (com cache do npm).
3. **Instalação** das dependências com `npm ci`.
4. **Execução** dos testes gerando o relatório Mochawesome.
5. **Armazenamento** do relatório como artefato da execução (download).
6. **Publicação** do relatório no GitHub Pages (URL navegável).

<!-- 📸 PRINT: cole aqui a imagem da pipeline executada com sucesso (aba Actions) -->

---

## 🚀 Execução Manual da Pipeline

1. Acesse a aba **Actions** do repositório no GitHub.
2. Selecione o workflow **"CI - Testes Automatizados"**.
3. Clique no botão **"Run workflow"**.
4. Escolha a branch e confirme.
5. Acompanhe a execução em tempo real pelos logs.

<!-- 📸 PRINT: cole aqui a imagem do botão "Run workflow" -->

---

## 📋 Monitoramento das Execuções

Na aba **Actions** é possível:

- Visualizar o status de cada execução (sucesso ou falha).
- Inspecionar os logs detalhados de cada etapa.
- Baixar o relatório em **Artifacts → `relatorio-mochawesome`**.
- Acessar o relatório publicado no **GitHub Pages**.

> ℹ️ Para a publicação no GitHub Pages funcionar, habilite em **Settings → Pages → Source: GitHub Actions**.

<!-- 📸 PRINT: cole aqui a imagem do artefato disponível para download -->

---

## 📚 Conceitos Aplicados

- **Integração Contínua (CI):** validar o código com frequência, executando os testes a cada alteração.
- **Pipeline:** sequência automatizada de etapas (checkout → testes → relatório → publicação).
- **GitHub Actions:** workflows em YAML compostos por *jobs* e *steps* executados em *runners*.
- **Gatilhos/Eventos (`on`):** definem quando a automação roda (push, manual e agendado).
- **Cron:** expressão `0 12 * * *` que define o agendamento (sempre em UTC).
- **Testes automatizados:** validação do comportamento esperado da aplicação.
- **Reporter de testes:** o Mochawesome transforma o resultado em um relatório legível.
- **Artefatos:** arquivos gerados pela pipeline e armazenados para consulta posterior.
- **`npm ci`:** instalação limpa e reprodutível baseada no `package-lock.json`, ideal para CI.

---

## 👨🏽‍💻 Autor

**Bruno Ruaro**
brunoruaro@alunos.utfpr.edu.br
Disciplina: Integração Contínua

---

## 📄 Licença

Projeto desenvolvido para fins acadêmicos.
