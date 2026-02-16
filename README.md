# Olist E-Commerce — Predição de Satisfação de Clientes

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Orange](https://img.shields.io/badge/Orange-Data%20Mining-E67E22?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Dataset](https://img.shields.io/badge/Dataset-95k%2B%20pedidos-blue?style=flat)

> Classificação binária para predição de satisfação de clientes em e-commerce brasileiro, identificando os principais drivers de insatisfação para suportar decisões de negócio.

---

## 📖 Visão Geral

Projeto de Machine Learning aplicado ao dataset público **Olist** com **94.994 pedidos** de e-commerce brasileiro. O objetivo é prever se um cliente ficará satisfeito ou insatisfeito com base em atributos do pedido (preço, frete, prazo de entrega, estado, categoria do produto), permitindo ações preventivas para reduzir churn e melhorar a experiência do cliente.

---

## 📊 Principais Resultados

| Modelo | AUC | Accuracy | F1 Score | Precision | Recall |
|--------|-----|----------|----------|-----------|--------|
| **Random Forest** | **0.660** | **0.819** | **0.895** | **0.826** | **0.977** |
| Logistic Regression | 0.654 | 0.808 | 0.891 | 0.808 | 0.993 |
| Naive Bayes | 0.642 | 0.789 | 0.880 | 0.797 | 0.984 |

- **Melhor modelo:** Random Forest com F1 Score de 0.895
- **Validação:** Validação Cruzada Estratificada com 10 Folds

---

## 💡 Principais Insights

- **`delivery_delay_days` é o principal driver de insatisfação** — entregas atrasadas correlacionam fortemente com avaliações negativas
- **Relações entre features e satisfação são predominantemente não-lineares**, favorecendo modelos ensemble sobre modelos lineares
- **Desbalanceamento de classes (79% satisfeitos vs 21% insatisfeitos)** exige métricas além de accuracy — AUC e F1 Score são mais representativas da performance real
- **Transformação de problema multiclasse (5 notas) para binário** melhorou performance e alinhamento com a aplicação de negócio

---

## 🔬 Metodologia

### 1. Exploração de Dados
- Distribuição da variável alvo e análise de desbalanceamento
- Detecção de outliers via Box Plot
- Estatísticas descritivas e correlações entre features

### 2. Pré-processamento
- Binarização da variável alvo: `satisfeito` (review_score ≥ 4) | `insatisfeito` (review_score < 4)
- Imputação de missing values
- Normalização z-score para features numéricas
- One-hot encoding para variáveis categóricas (27 estados, 73 categorias de produto)

### 3. Feature Engineering
- Criação de `delivery_delay_days` = data de entrega real − data de entrega estimada
- Feature com maior poder preditivo do modelo final

### 4. Modelagem
Três paradigmas distintos de classificação:
- **Linear:** Regressão Logística com regularização Ridge (L2)
- **Ensemble:** Random Forest com 100 árvores
- **Probabilístico:** Naive Bayes

### 5. Avaliação
- Validação Cruzada Estratificada com 10 Folds
- Métricas: AUC, Accuracy, F1 Score, Precision, Recall
- Análise de curva ROC e matriz de confusão

---

## 📦 Dataset

| Atributo | Detalhe |
|----------|---------|
| **Fonte** | [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| **Registros** | 94.994 pedidos |
| **Features** | 12 colunas |
| **Variável Alvo** | Satisfação binária (`satisfeito`: review_score ≥ 4 \| `insatisfeito`: review_score < 4) |

**Features principais:** `price`, `freight_value`, `delivery_delay_days`, `customer_state`, `product_category_name`, `payment_type`, `payment_installments`, `product_weight_g`, `product_length_cm`

---

## 🛠️ Stack Tecnológica

- **Orange Data Mining** — Pipeline visual de Machine Learning
- **Python** — Preparação e consolidação dos dados
- **Algoritmos:** Random Forest, Logistic Regression, Naive Bayes

---

## 📁 Estrutura do Projeto

```
olist-customer-satisfaction/
│
├── data/
│   └── olist_consolidated.csv      # Dataset consolidado (94.994 registros)
│
├── project/
│   └── olist_analysis.ows          # Pipeline completo no Orange Data Mining
│
├── images/                          # Screenshots do pipeline
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 👨‍💻 Autor

**Luiz Eduardo Santos Monteiro**

- GitHub: [@Luiz-mnt](https://github.com/Luiz-mnt)
- LinkedIn: [luizsntsmonteiro](https://linkedin.com/in/luizsntsmonteiro)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

**⭐ Se este projeto foi útil para você, considere dar uma estrela!**

</div>
