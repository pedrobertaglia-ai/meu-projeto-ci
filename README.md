# 🚀 Laboratório: GitHub Actions Local com act

## 📌 Objetivo

Simular a criação e execução de pipelines de CI/CD localmente utilizando a ferramenta `act`, garantindo que os workflows funcionem corretamente antes do envio para o GitHub.

---

## 🛠️ Tecnologias Utilizadas

* Git
* Docker
* act
* GitHub Actions

---

## 📁 Estrutura do Projeto

```
.
├── .github/
│   └── workflows/
│       ├── 01-hello-local.yml
│       └── 02-pipeline-principal.yml
├── README.md
└── comandos.txt
```

---

## ⚙️ Parte 2 — Validação do Primeiro Workflow

O workflow `01-hello-local.yml` foi criado para validar a execução local com o `act`.

### ✔️ Resultado do comando:

```
act -l
```

### 📊 Saída:

```
Stage  Job ID         Job name        Workflow name
0      teste-basico   teste-basico    Hello Local
```

### ✅ Conclusão

O job `teste-basico` está corretamente posicionado no **Stage 0**, indicando que não possui dependências.

---

## 🔄 Parte 3 — Validação do Pipeline (DAG)

O workflow `02-pipeline-principal.yml` foi projetado com múltiplos jobs e dependências utilizando `needs`.

### ✔️ Resultado do comando:

```
act -l
```

### 📊 Saída:

```
Stage  Job ID              Job name
0      setup-e-lint        setup-e-lint
1      testes-unitarios    testes-unitarios
1      scan-de-seguranca   scan-de-seguranca
2      build-e-deploy      build-e-deploy
```

### ✅ Análise da Arquitetura

* **Stage 0**:

  * `setup-e-lint` inicia o pipeline

* **Stage 1 (Execução paralela)**:

  * `testes-unitarios`
  * `scan-de-seguranca`
  * Ambos dependem de `setup-e-lint` e são executados simultaneamente

* **Stage 2**:

  * `build-e-deploy` depende dos dois jobs anteriores

### ✔️ Conclusão

O pipeline foi corretamente estruturado como um **DAG (Grafo Direcionado Acíclico)**, respeitando todas as dependências.

---

## ⚡ Parte 4 — Execução Avançada

### 🐳 Execução com imagem customizada

```
act -W .github/workflows/02-pipeline-principal.yml -P ubuntu-latest=node:slim
```

✔️ Permite simular um ambiente específico de execução.

---

### 🎯 Execução de job isolado

```
act -j scan-de-seguranca
```

✔️ Executa apenas o job de segurança, útil para debugging.

---

## 🧠 Comprovação de Paralelismo

Durante a execução completa do pipeline, foi possível observar que os jobs:

* `testes-unitarios`
* `scan-de-seguranca`

foram executados simultaneamente.

### 🔍 Evidências:

* Os logs aparecem **intercalados no terminal**
* O `act` cria **containers Docker independentes**
* Ambos pertencem ao **Stage 1**

### ✅ Conclusão

Isso comprova que os jobs foram executados em paralelo, conforme esperado no modelo de execução do GitHub Actions.

---

## 📄 Registro de Comandos

O arquivo `comandos.txt` contém o histórico dos principais comandos utilizados, incluindo:

* `act -l` (listagem de jobs)
* `act -n` (dry-run)
* Execução com imagem customizada
* Execução de job isolado

---

## 🎯 Conclusão Geral

O uso do `act` permite:

* Validar pipelines localmente
* Reduzir consumo de minutos no GitHub Actions
* Identificar erros rapidamente
* Simular ambientes reais de CI/CD com Docker

---

