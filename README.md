# Instacart: comportamento de compra

Projeto do bootcamp de Análise de Dados da TripleTen (Sprint 3).

**Objetivo:** limpar os dados de pedidos de uma plataforma de entrega de supermercado e descrever os hábitos de compra dos clientes.

**O que fiz:** tratamento de valores ausentes e duplicados nas cinco tabelas, análise dos pedidos por dia da semana e horário e comparação entre quarta-feira e sábado.

## 🚀 Tecnologias

- Python: pandas, NumPy, Matplotlib
- Limpeza de dados e análise exploratória
- Jupyter Notebook
- Ambiente usado: Python 3.9 (plataforma da TripleTen)

## 📁 Estrutura

```
.
├── README.md
├── instacart_analise.ipynb                        # análise completa, com resultados salvos
└── TripleTen_DA_05_DADOS_instacart_orders.csv     # tabela de pedidos
```

## ▶️ Como rodar

O notebook já está salvo com todos os resultados, então dá para ler a análise direto aqui no GitHub.

Para executar de novo na sua máquina:

```bash
git clone https://github.com/juliagabriellerocha-lgtm/instacart-analise-pedidos.git
cd instacart-analise-pedidos
pip install pandas numpy matplotlib jupyter
jupyter notebook instacart_analise.ipynb
```

As outras quatro tabelas (`products.csv`, `order_products.csv`, `aisles.csv` e `departments.csv`) foram fornecidas pela TripleTen e não estão neste repositório. O notebook lê as cinco tabelas na pasta `/datasets/` (`instacart_orders.csv`, `products.csv`, `order_products.csv`, `aisles.csv` e `departments.csv`); para rodar localmente, coloque os CSVs nessa pasta ou ajuste os caminhos nas células de carregamento.

## ⚠️ Limitações e próximos passos

- A análise é descritiva: mostra padrões de pedidos por dia e horário, não as causas desses padrões.
- Próximo passo: cruzar dia e horário com departamentos e produtos para apoiar decisões de estoque e promoção.

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/juliarocha-comercial) | juliagabriellerocha@outlook.com
