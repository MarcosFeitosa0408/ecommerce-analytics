# E-commerce brasileiro | Vendas, entregas e satisfação na Olist

**Marcos Feitosa** · [LinkedIn](https://www.linkedin.com/in/marcosfeitosa-analista/) · [GitHub](https://github.com/MarcosFeitosa0408) · [Portfólio](https://marcosfeitosa-dev.com.br/)

Como as avaliações variam com o prazo de entrega? Quais estados concentram mais vendas? Este projeto usa **Python e Pandas** para combinar pedidos, itens, produtos, clientes e avaliações da Olist e responder a essas perguntas.

## Exemplo de cálculo

Um pedido tem dois itens de R$ 100 e R$ 50. Outro tem um item de R$ 200. São três linhas de venda, mas apenas dois pedidos. Essa diferença muda o cálculo do ticket médio.

| Receita dos itens | Pedidos | Ticket médio | Nota média | Entregas atrasadas |
| ---: | ---: | ---: | ---: | ---: |
| R$ 350,00 | 2 | R$ 175,00 | 4,0 de 5 | 50% |

Valores reproduzidos com a [amostra sintética dos testes](tests/test_analyzer.py). O primeiro pedido recebeu nota 5 e chegou dois dias antes do prazo. O segundo recebeu nota 3 e chegou cinco dias depois. Cada pedido contribui uma vez para a nota média e para a taxa de atraso. A tabela ilustra o cálculo e não representa os resultados da base completa.

## Da base aos indicadores

```mermaid
flowchart LR
    A[Arquivos CSV] --> B[Limpeza de pedidos e avaliações]
    B --> C[Integração por item]
    C --> D[Receita e ticket por estado]
    C --> E[Prazo e nota por pedido]
```

| Pergunta | Como analisar |
| --- | --- |
| Quanto foi vendido? | Somar os preços dos itens dos pedidos entregues, sem incluir frete. |
| Onde o ticket médio é maior? | Dividir a receita de cada estado pelo número de pedidos distintos naquele estado. |
| Como o atraso se relaciona com a satisfação? | Comparar a nota média e o número de avaliações por faixa de atraso. A comparação mostra associação, sem estabelecer causalidade. |

A limpeza mantém pedidos entregues com data de entrega registrada. O cálculo considera atraso quando a diferença em dias entre a entrega e a previsão é positiva.

### Como identificar recompras

A Olist atribui um `customer_id` a cada pedido. A integração usa essa chave para buscar o `customer_unique_id`, que identifica o mesmo consumidor em pedidos diferentes. O indicador `total_clientes` conta esses consumidores. A análise RFM agrupa as compras por consumidor e calcula os dias desde a última compra, a quantidade de pedidos distintos e a soma dos preços dos itens.

Os [testes de recompra](tests/test_analyzer.py) usam dados sintéticos. Em um cenário, três pedidos do mesmo consumidor somam R$ 1.250. Em outro, dois pedidos com três itens somam R$ 350 e contam como um único cliente. A validação com a base completa da Olist permanece pendente.

## Como executar

Use Git e Python 3.11 ou superior. Na pasta em que deseja baixar o projeto, execute:

```bash
git clone https://github.com/MarcosFeitosa0408/ecommerce-analytics.git
cd ecommerce-analytics
python -m venv .venv
```

Ative o ambiente com `.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux e macOS. Em seguida, instale as dependências e rode os testes com dados sintéticos:

```bash
python -m pip install -r requirements.txt
python -m pytest -q tests/test_analyzer.py
```

### Análise com dados da Olist

Baixe o [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e extraia os CSVs diretamente em `data/raw/`, mantendo os nomes originais. Abra o interpretador com `python` na raiz do projeto e execute:

```python
from src.loader import load_table
from src.cleaner import clean_orders, clean_reviews, merge_master_table
from src.analyzer import calculate_kpis, revenue_by_state, analyze_delay_vs_satisfaction

base = merge_master_table(
    orders=clean_orders(load_table("orders")),
    order_items=load_table("order_items"),
    customers=load_table("customers"),
    reviews=clean_reviews(load_table("reviews")),
    products=load_table("products"),
    category_names=load_table("category_names"),
)
print(calculate_kpis(base))
print(revenue_by_state(base))
print(analyze_delay_vs_satisfaction(base))
```

## Código do projeto

[Leitura dos CSVs](src/loader.py) · [Limpeza e integração](src/cleaner.py) · [Indicadores](src/analyzer.py) · [Gráficos](src/visualizer.py) · [Dependências](requirements.txt)

[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
