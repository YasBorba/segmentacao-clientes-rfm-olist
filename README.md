# 🛒 Segmentação de Clientes com RFM e K-means (Olist)

> **31% dos clientes geram 62% da receita.** Segmentação de 93 mil clientes de um e-commerce brasileiro usando SQL (DuckDB) e K-means.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YasBorba/segmentacao-clientes-rfm-olist/blob/main/06_segmentacao_rfm_olist.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-DuckDB-FFF000)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## 🎯 Objetivo

Identificar grupos de clientes com comportamentos de compra parecidos e propor uma estratégia de marketing para cada um, a partir da análise **RFM**:
- **Recência:** dias desde a última compra
- **Frequência:** número de compras
- **Monetário:** valor total gasto

## 📊 Principais descobertas

### 1. A Olist tem um problema de retenção

**96,9% dos clientes fizeram uma única compra** (o máximo foi 17). Por ter tão pouca variação, a frequência ficou fora do agrupamento e foi usada só para descrever os segmentos.

### 2. Três segmentos de clientes

![Segmentos de clientes: recência × valor gasto](01_segmentos_rfm.png)

| Segmento | Clientes | Última compra (mediana) | Gasto (mediana) | Recompra | Receita |
|---|---|---|---|---|---|
| **Valiosos** | 31% | 170 dias | R$ 217 | 6,5% | **62%** |
| **Recentes de baixo valor** | 39% | 147 dias | R$ 67 | 0,9% | 17% |
| **Sumiram** | 30% | 417 dias | R$ 100 | 2,1% | 22% |

### 3. A receita é concentrada

![Participação de cada segmento nos clientes e na receita](02_clientes_vs_receita.png)

Os **Valiosos** são 31% dos clientes, mas geram 62% do faturamento, e têm a maior taxa de recompra (cerca de 7 vezes a dos Recentes de baixo valor).

## 💡 Recomendações

| Segmento | Estratégia |
|---|---|
| Valiosos | Retenção: programa de fidelidade e atendimento prioritário |
| Recentes de baixo valor | Estimular a 2ª compra e um ticket maior: cupom, frete grátis acima de um valor, produtos complementares |
| Sumiram | Reativação de baixo custo, como campanhas por e-mail |

## 🔧 Metodologia

1. **SQL (DuckDB):** cálculo do RFM com CTEs, considerando só pedidos entregues e o `customer_unique_id`. O `customer_id` da base muda a cada pedido, e usá-lo faria todos os clientes terem frequência 1.
2. **Data de referência:** o dia seguinte à última compra da base, e não a data atual, para refletir o período dos dados.
3. **Preparação:** transformação logarítmica do valor gasto (assimetria de 9,21 para 0,53) e padronização das variáveis.
4. **K-means:** o método do cotovelo e a silhueta indicaram 3 grupos.
5. **Nomes dos segmentos:** atribuídos por regra (maior recência = Sumiram; entre os demais, maior gasto = Valiosos), para não depender da numeração dos grupos.

## ⚠️ Limitações

- A silhueta de 0,361 indica uma separação moderada: os clientes formam um contínuo, e os segmentos são cortes úteis nesse contínuo.
- Os dados vão de 2016 a 2018; os segmentos são uma fotografia daquele período.
- O valor gasto inclui o frete.

## ▶️ Como executar

Clique em **Abrir no Colab** e use *Ambiente de execução → Executar tudo*. Os dados são baixados automaticamente do Kaggle.

## 📁 Dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

## 📬 Contato

[LinkedIn](https://www.linkedin.com/in/yasborba/) · [GitHub](https://github.com/YasBorba)
