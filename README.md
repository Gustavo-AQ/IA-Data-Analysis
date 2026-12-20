# IA Data Analysis

Análise de dados em linguagem natural com pandas e PandasAI, usando um modelo de IA local via Ollama.

## Objetivo

Carregar um arquivo CSV e fazer perguntas sobre os dados em português ou inglês. A resposta volta como texto, tabela ou gráfico, gerado pelo PandasAI a partir do DataFrame.

## Stack

- Python 3.12 e `uv`
- pandas e PandasAI (`SmartDataframe`)
- LangChain com Ollama (modelos locais, como `deepseek-r1:8b` e `mistral`)
- Streamlit para a interface web
- Jupyter Notebook para os testes exploratórios

## Estrutura

- `src/main.py`: app Streamlit com upload de CSV, prompt e exibição da resposta (texto, tabela ou gráfico)
- `src/pandasai_ollama.ipynb`: notebook com exemplos de perguntas sobre a base de população
- `src/data/`: bases CSV de exemplo (população, Titanic, salários em ciência de dados e comportamento de clientes em e-commerce)
- `exports/charts/`: gráficos gerados pelo PandasAI

## Como rodar

Pré-requisitos: Python 3.12, [uv](https://docs.astral.sh/uv/) e [Ollama](https://ollama.com) instalados.

```sh
# baixar o modelo usado pelo app
ollama pull deepseek-r1:8b

# instalar as dependências
uv sync

# iniciar a interface
uv run streamlit run src/main.py
```

Para o notebook, baixe também o modelo `mistral` (`ollama pull mistral`) e abra `src/pandasai_ollama.ipynb` no Jupyter ou no VS Code.

## Licença

MIT. Veja [LICENSE](LICENSE).
