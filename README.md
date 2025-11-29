# Análise de Sentimento (NLP): Classificação de Críticas de Filmes

## Objetivo do Projeto

O objetivo principal deste projeto de **Processamento de Linguagem Natural (NLP)** é construir e otimizar um modelo de classificação binária capaz de prever o sentimento de uma crítica de filme (IMDB Reviews), classificando-o como **Positivo** ou **Negativo**.

## Metodologia e Pipeline

O projeto seguiu o pipeline padrão de NLP para classificação de texto:

1.  **Pré-processamento de Texto:**
    * Remoção de tags HTML e caracteres não alfabéticos.
    * Tokenização e conversão para minúsculas.
    * Remoção de **Stopwords** (palavras comuns irrelevantes).

2.  **Vetorização (Feature Engineering):**
    * O texto limpo foi transformado em vetores numéricos de *features* utilizando o algoritmo **TF-IDF (Term Frequency–Inverse Document Frequency)**, limitando o vocabulário a 10.000 termos para eficiência.

3.  **Modelagem:**
    * Utilização da **Regressão Logística** como algoritmo, ideal para *datasets* de alta dimensionalidade (10.000 features).
    * Otimização via **Grid Search** no parâmetro de regularização (`C`).

4.  **Serialização:**
    * O modelo selecionado e o vetorizador foram serializados para uso em produção.

## Resultados Finais

O modelo de Regressão Logística demonstrou alta performance e robustez na classificação do sentimento.

| **Modelo Selecionado** | Regressão Logística Otimizada | Parâmetros ideais: `C=1.0`, `penalty='l2'`. |
|:-|:-||
| **Acurácia (Teste)** | **$89.14\%$** | O modelo acerta o sentimento em mais de 89% das vezes. |

### Interpretabilidade

A análise dos coeficientes do modelo revelou os tokens mais importantes na classificação:

| Sentimento | Exemplos de Palavras-Chave (Tokens) |
| :--- | :--- |
| **Positivo** | `great`, `excellent`, `best`, `perfect`, `wonderful` |
| **Negativo** | `worst`, `waste`, `bad`, `awful`, `boring` |

## Fonte de Dados

* **Dataset:** IMDB Dataset of 50k Movie Reviews (Kaggle).
* **Colunas:** `review` (texto) e `sentiment` (rótulo).