# 📦 Automação de Estoque Crítico com n8n

## 📋 Sobre o Projeto

Esta automação foi desenvolvida utilizando n8n para auxiliar empresas no controle de estoque e no processo de reposição de produtos.

Todos os dias às 09:00 da manhã, o sistema verifica automaticamente os níveis de estoque registrados em uma planilha do Google Sheets, identifica os produtos que estão abaixo do estoque mínimo definido e envia um relatório por e-mail para o responsável pelas compras ou para o gestor do setor.

Dessa forma, a equipe responsável consegue visualizar rapidamente quais produtos precisam ser comprados, evitando rupturas de estoque e problemas operacionais.

---

## 🎯 Objetivo

Automatizar a identificação de produtos com estoque crítico e informar diariamente o setor responsável pelas compras através de um relatório enviado por e-mail.

---

## ⚙️ Funcionamento da Automação

### 1. Agendamento

O workflow inicia automaticamente todos os dias às **09:00 da manhã**.

### 2. Leitura da Base de Dados

O n8n acessa uma planilha do Google Sheets contendo informações dos produtos, incluindo:

* Nome do produto
* Estoque atual
* Estoque mínimo

### 3. Análise dos Produtos

O sistema compara o estoque atual com o estoque mínimo de cada item.

Regra utilizada:

```text
ESTOQUE_ATUAL < ESTOQUE_MINIMO
```

Os produtos que atendem essa condição são considerados itens com estoque crítico.

### 4. Geração do Relatório

Após a análise, o n8n gera automaticamente um arquivo Excel (.xlsx) contendo apenas os produtos que precisam de reposição.

### 5. Notificação por E-mail

O relatório é enviado automaticamente por e-mail para o gestor ou setor de compras.

O e-mail informa que existem produtos abaixo do estoque mínimo e anexa a planilha contendo os itens que necessitam de reposição.

---

## 🔄 Fluxo da Automação

```text
09:00
  │
  ▼
Ler Google Sheets
  │
  ▼
Analisar Estoque Atual
  │
  ▼
Separar Produtos Abaixo do Estoque Mínimo
  │
  ▼
Gerar Relatório Excel (.xlsx)
  │
  ▼
Enviar E-mail ao Responsável
```

---

## 📈 Benefícios

* Redução de falhas humanas.
* Monitoramento automático do estoque.
* Agilidade no processo de compras.
* Evita falta de produtos.
* Relatórios gerados automaticamente.
* Processo executado sem intervenção manual.

---

## 🛠 Tecnologias Utilizadas

* n8n
* Google Sheets
* Gmail
* Excel (.xlsx)

---

## 👨‍💻 Autor

Gustavo Souza Silva

Projeto desenvolvido para estudos e demonstração de automação de processos empresariais utilizando n8n.
