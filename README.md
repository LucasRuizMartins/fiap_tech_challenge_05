# Challenge 05 - PEDE Datathon

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

Projeto de Ciência de Dados para o Datathon PEDE (Passos Mágicos) — Challenge 05.

## Ambiente Conda

Para criar e ativar o ambiente do projeto:

```bash
conda env create --name challenge_05 -f environment.yml
conda activate challenge_05
```

Para atualizar o ambiente caso novas dependências sejam adicionadas ao `environment.yml`:

```bash
conda env update --name challenge_05 --file environment.yml --prune
```

## Organização do Projeto

```
├── Makefile           <- Comandos úteis como `make data` ou `make create_environment`
├── README.md          <- Documentação principal do projeto
├── environment.yml    <- Definição do ambiente Conda e pacotes de Ciência de Dados
├── data
│   ├── external       <- Dados de fontes externas
│   ├── interim        <- Dados intermediários já transformados
│   ├── processed      <- Datasets finais e canônicos prontos para modelagem
│   └── raw            <- Dados brutos e imutáveis (`BASE DE DADOS PEDE - DATATHON.xlsx`)
│
├── docs               <- Documentação do projeto
│
├── models             <- Modelos treinados e serializados, predições ou resumos
│
├── notebooks          <- Jupyter notebooks (ex.: `1.0-lr-initial-data-exploration.ipynb`)
│
├── pyproject.toml     <- Metadados do pacote `challenge_05` e configuração do `ruff`
│
├── references         <- Dicionários de dados, manuais e materiais de apoio (`PEDE_ Pontos importantes - 2025.pdf`)
│
├── reports            <- Análises geradas (HTML, PDF, etc.)
│   └── figures        <- Gráficos e figuras gerados para relatórios
│
└── challenge_05       <- Código-fonte do projeto como módulo Python instalável
    │
    ├── __init__.py             <- Torna `challenge_05` um pacote Python
    ├── config.py               <- Variáveis globais e caminhos do projeto
    ├── dataset.py              <- Scripts para ingestão e preparação dos dados
    ├── features.py             <- Engenharia de features para modelagem
    ├── modeling
    │   ├── __init__.py
    │   ├── predict.py          <- Inferência com modelos treinados
    │   └── train.py            <- Treinamento de modelos
    └── plots.py                <- Código para geração de visualizações
```

--------

