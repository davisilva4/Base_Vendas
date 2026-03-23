# 📊 Projeto de Modelagem de Dados (Exercício Prático)

![Visão Geral do Dashboard](dashboards/images/dashboard_overview.png)

## 🎯 Objetivo

Este projeto foi desenvolvido com o objetivo de **treinar modelagem de dados e construção de relacionamentos entre tabelas**, simulando um cenário próximo ao encontrado em projetos de BI e Data Warehouse.

---

## 🧱 Arquitetura Utilizada

Foi aplicada a **arquitetura medalhão**, organizando o fluxo de dados em diferentes camadas:

- **Bronze (raw)** → dados brutos extraídos de arquivos Excel  
- **Silver** → dados tratados e padronizados  
- **Gold** → dados modelados em formato analítico (dimensões e fatos)  

Essa abordagem permitiu separar claramente:
- ingestão  
- transformação  
- consumo  

---

## ⚙️ Processamento de Dados

O tratamento dos dados foi realizado utilizando **pandas**, com foco em:

- limpeza e padronização de dados  
- remoção de duplicidades  
- criação de tabelas dimensionais  
- geração de chaves substitutas (IDs)  
- preparação da tabela fato  

---

## 🧩 Modelagem de Dados

Na camada Gold, foi construída uma modelagem no formato **estrela (star schema)**, contendo:

### Tabelas dimensão:
- clientes  
- produtos  
- lojas  
- datas  

### Tabelas fato:
- vendas  
- devoluções  

As tabelas foram estruturadas utilizando:
- chaves primárias nas dimensões  
- chaves estrangeiras nas fatos  
- granularidade definida para análises  

---

## 📈 Visualização e Relacionamentos

Os dados modelados foram importados para o **Power BI**, onde:

- os relacionamentos entre tabelas foram configurados (1:N)  
- foi aplicada direção de filtro unidirecional  
- o modelo foi organizado para análise eficiente  

---

## 🧠 Aprendizados

Este exercício permitiu consolidar:

- conceitos de modelagem dimensional  
- separação entre tabelas fato e dimensão  
- importância da preparação de dados antes da visualização  
- boas práticas na construção de modelos analíticos  

---

## 🚀 Próximos passos

- evolução para pipelines mais automatizados  
- melhoria na reutilização de código  
- implementação de cenários mais próximos de produção  

---
