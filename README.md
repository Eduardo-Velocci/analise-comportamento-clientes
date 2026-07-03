# 🛍️ Customer Shopping Behavior Analysis

Análise de comportamento de compra de clientes de uma rede varejista, usando **Python**, **PostgreSQL/SQL** e **Power BI** para gerar insights sobre vendas, engajamento e estratégias de marketing.

## 📌 Contexto do Projeto

Uma empresa varejista quer entender melhor o comportamento de compra dos seus clientes para melhorar vendas, satisfação e fidelização. A gestão percebeu mudanças nos padrões de compra entre diferentes perfis demográficos, categorias de produto e canais de venda (online x offline), e quer identificar quais fatores, descontos, avaliações, sazonalidade, formas de pagamento — realmente influenciam as decisões de compra e a recompra.

**Pergunta de negócio:**
> Como a empresa pode usar os dados de comportamento de compra para identificar tendências, melhorar o engajamento do cliente e otimizar estratégias de marketing e produto?

## 🗂️ Dataset

- **3.900 linhas × 18 colunas**
- Dados de comportamento de compra: idade, gênero, categoria de produto, valor da compra, avaliação, assinatura, forma de pagamento, frequência de compra, entre outros.

## 🔧 Etapas do Projeto

### 1. Importação e carga dos dados
Carregamento do `customer_shopping_behavior.csv` com `pandas`.

### 2. Análise Exploratória (EDA)
- `df.head()`, `df.info()`, `df.describe(include='all')` e `df.isnull().sum()` para entender estrutura, tipos e distribuição dos dados.
- Insights iniciais: idade média ~44 anos (18 a 70), gasto médio ~US$ 59,76, maioria do público masculino (2.652 de 3.900 clientes).

### 3. Tratamento de valores ausentes
- 37 valores nulos identificados apenas na coluna `Review Rating`.
- Preenchimento pela **mediana por categoria de produto** (não a mediana global), garantindo um valor mais representativo:
```python
df.groupby('Category')['Review Rating'].transform(lambda x: x.fillna(x.median()))
```

### 4. Padronização de colunas (snake_case)
Nomes de colunas convertidos para minúsculo, espaços substituídos por underline e ajustes como `purchase_amount_(usd)` → `purchase_amount`.

### 5. Criação de novas colunas
- `age_group`: faixas etárias em 4 quartis (`pd.qcut`) — *Young Adult, Adult, Middle-aged, Senior*.
- `purchase_frequency_days`: conversão da frequência textual (Weekly, Monthly, Annually...) em número de dias, via dicionário de mapeamento.

### 6. Remoção de coluna redundante
Identificado que `discount_applied` e `promo_code_used` eram idênticas em 100% das linhas — coluna duplicada removida.

### 7. Carga no banco de dados
Dados tratados gravados em **PostgreSQL** (via SQLAlchemy + psycopg2, credenciais via `.env`) na tabela `customer` do banco `customer_behavior`.

## 📊 Análise com SQL

Consultas escritas para responder perguntas de negócio, entre elas:
- Receita total: clientes homens vs. mulheres
- Clientes que usaram desconto mas gastaram acima da média
- Top 5 produtos por avaliação média
- Comparação de gasto médio: entrega Padrão vs. Expressa
- Assinantes vs. não assinantes: gasto médio e receita total
- Top 5 produtos com maior % de compras com desconto
- Segmentação de clientes: Novos, Recorrentes e Fiéis
- Top 3 produtos mais comprados por categoria
- Relação entre recorrência de compra (>5 compras) e propensão a assinatura
- Contribuição de receita por faixa etária

## 📈 Dashboard (Power BI)

Construção de um dashboard interativo no Power BI consolidando os principais indicadores e segmentações identificados na análise SQL, para visualização executiva dos resultados.

## 🛠️ Stack utilizada

`Python` `Pandas` `PostgreSQL` `SQLAlchemy` `psycopg2` `SQL` `Power BI`

## 🎯 Aprendizados

Projeto ponta a ponta de um pipeline de análise de dados: da limpeza e modelagem em Python, passando pela análise de negócio em SQL, até a visualização final em Power BI, conectando decisões técnicas (como tratamento de nulos por grupo) a perguntas reais de negócio.

---

*Projeto desenvolvido como parte da minha transição de carreira para Dados/BI.*