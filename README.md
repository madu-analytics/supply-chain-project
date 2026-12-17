# Análise de Eficiência em Supply Chain — Veloce Distribuidora

Projeto de portfólio focado em **Análise de Dados aplicados à Logística e Supply Chain**, com o objetivo de diagnosticar gargalos operacionais e financeiros de ponta a ponta (do recebimento de fornecedores até a entrega ao cliente final).

---

## Contexto e Problema de Negócio

A **Veloce Distribuidora** é uma empresa de médio porte sediada em Guarulhos (SP) que distribui eletrônicos e acessórios de casa inteligente para 5 regiões do Brasil, operando com **3 Centros de Distribuição (SP, MG e PR)**, **4 transportadoras parceiras** e **6 fornecedores**.

Nos últimos **6 meses (julho a dezembro de 2026)**, a diretoria identificou um cenário crítico:
* Aumento de **~18% no custo logístico**;
* Queda na satisfação dos clientes;
* Dobro de reclamações por **atrasos na entrega** e **pedidos incompletos (ruptura de estoque)**.

O objetivo deste projeto é centralizar os dados dispersos, calcular os principais KPIs logísticos e entregar um dashboard executivo no Power BI para responder *onde* o dinheiro está sendo desperdiçado e *quais* são os principais gargalos.

---

## Ferramentas Utilizadas

* **LibreOffice Calc:** Criação da base de dados simulada, geração aleatória controlada, limpeza, formatação e cálculo inicial de KPIs (funções `SE`, `E`, `OU`, `ESCOLHER`, `MÉDIASE`, `CONT.SE`, `ARRED`, entre outras).
* **Power BI / Power Query:** *(em andamento)* Tratamento de dados, modelagem e construção do dashboard executivo.
* **GitHub:** Versionamento e documentação do projeto.

---

## Estrutura do Repositório

```text
├── dados/
│   └── veloce_supply_chain.xlsx   # Base de dados tratada (jul–dez/2026)
├── power_bi/
│   └── veloce_dashboard.pbix      # Dashboard interativo no Power BI (em breve)
├── imagens/
│   └── (prints das telas do dashboard)
└── README.md
