# 📊 Controle de Vendas com Tabelas Dinâmicas (Excel)

Sistema de controle e análise de vendas desenvolvido em **Microsoft Excel**, utilizando **tabela principal estruturada**, **tabelas dinâmicas**, **segmentações de dados** e **gráficos interativos**.

O objetivo é facilitar a análise de vendas diárias ao longo do mês, permitindo filtros rápidos e visualização clara dos dados.

---

## 🚀 Funcionalidades

- 📋 Tabela principal como fonte única de dados  
- 📈 Tabelas dinâmicas automáticas  
- 🎛 Segmentação de dados compartilhada entre múltiplas tabelas e gráficos  
- 📊 Gráficos dinâmicos com informações distintas  
- 🔄 Atualização automática ao inserir novos registros  
- 📆 Análise mensal (dias 1 a 31)  
- 📉 Média diária de vendas (5 a 13 vendas/dia)

---

## 🗂 Estrutura do Arquivo

### 📋 Tabela Principal
- **Nome da tabela:** `Planilha5`
- **Intervalo de dados:**
  - Coluna A: A3 até A8
  - Coluna B: B3 até B8

> ⚠️ Todos os novos registros devem ser inseridos **abaixo da última linha da tabela**, garantindo a atualização automática das tabelas dinâmicas.

---

### 📈 Tabelas Dinâmicas
- Criadas a partir da **Tabela Principal**
- Usadas para:
  - Total de vendas
  - Média de vendas por dia
  - Análises por produto e período
- Atualização via:

---

### 🎛 Segmentações de Dados
- Segmentações conectadas a **mais de uma tabela dinâmica**
- Permitem filtrar simultaneamente:
- Produto
- Data
- Período

✔ Um único filtro afeta todos os gráficos e tabelas conectados.

---

### 📊 Gráficos
- Dois ou mais gráficos podem:
- Usar a **mesma tabela dinâmica**
- Apresentar **informações diferentes**
- Compartilhar a **mesma segmentação**

**Exemplo:**
- Gráfico 1: Total de vendas por dia
- Gráfico 2: Média de vendas por produto
- Ambos filtrados pelo mesmo produto ou período

---

## 🔄 Atualização dos Dados

1. Insira novos registros na **Tabela Principal**
2. Acesse a aba **Dados**
3. Clique em **Atualizar Tudo**
4. As tabelas dinâmicas e gráficos serão recalculados automaticamente

---

## ⚠️ Limitações Conhecidas

> ❌ Não é possível alterar a fonte de dados de uma Tabela Dinâmica quando ela está conectada a uma Segmentação que também está ligada a outras Tabelas Dinâmicas.

### Como resolver:
1. Desconectar as segmentações
2. Alterar a fonte de dados
3. Reconectar as segmentações às tabelas dinâmicas

---

## 🎯 Objetivo do Projeto

- Centralizar o controle de vendas
- Automatizar análises mensais
- Reduzir erros manuais
- Facilitar a tomada de decisão
- Oferecer uma visualização clara e interativa dos dados

---

## 🛠 Tecnologias Utilizadas

- Microsoft Excel
- Tabelas Estruturadas
- Tabelas Dinâmicas
- Segmentação de Dados
- Gráficos Dinâmicos

---

## 📌 Observações Finais

Este projeto foi desenvolvido com foco em **organização, escalabilidade e facilidade de uso**, podendo ser adaptado para diferentes volumes de dados e necessidades de análise.

---

## 📄 Licença

Este projeto é de uso livre para fins educacionais e internos.
