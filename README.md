# Brasil em Dados

Projeto desenvolvido para a disciplina de Ciência de Dados. Integra dados públicos do IBGE e do INEP para explorar padrões socioeconômicos e educacionais dos municípios brasileiros.

## Objetivos

- Preparar e integrar dados municipais do Censo Demográfico de 2022 e do IDEB de 2023.
- Explorar distribuições, valores ausentes e associações entre variáveis socioeconômicas e educacionais.
- Aplicar Análise de Componentes Principais (PCA) para resumir parte da informação das variáveis selecionadas.
- Comparar modelos de classificação para investigar se informações socioeconômicas ajudam a distinguir municípios acima e abaixo da mediana do IDEB.

A classificação é exploratória e não representa uma avaliação oficial da qualidade da educação. Os resultados descrevem associações e capacidade preditiva; não demonstram causalidade.

## Fontes de dados

- **INEP:** resultados do IDEB dos anos finais do Ensino Fundamental. O projeto utiliza indicadores de 2023 da rede pública.  
  [Resultados do IDEB — INEP](https://www.gov.br/inep/pt-br/areas-de-atuacao/pesquisas-estatisticas-e-indicadores/ideb/resultados/2005-2025)
- **IBGE:** população e rendimento domiciliar per capita do Censo Demográfico de 2022.  
  [SIDRA — IBGE](https://sidra.ibge.gov.br/)

Os notebooks não baixam os arquivos automaticamente. Coloque os dados de origem nos caminhos indicados abaixo antes de executar o notebook de preparação.

## Estrutura do projeto

```text
├── data/
│   ├── raw/
│   │   ├── inep/
│   │   │   └── divulgacao_anos_finais_municipios_2025.xlsx
│   │   └── ibge/
│   │       ├── ibge_escolaridade_censo_2022.csv
│   │       └── ibge_municipios_censo_2022.csv
│   └── processed/
│       ├── brasil_em_dados_municipios.csv
│       ├── educacao_municipios_2023.csv
│       ├── municipios.csv
│       ├── resultados_modelos_classicos.csv
│       └── suplemento_cursos_tecnicos_2023.csv
├── figures/
│   ├── ideb_por_faixa_de_renda.png
│   ├── matriz_correlacao_spearman.png
│   ├── municipios_componentes_pca.png
│   ├── pesos_componentes_pca.png
│   ├── populacao_versus_ideb.png
│   ├── renda_versus_ideb.png
│   └── variancia_explicada_pca.png
├── notebooks/
│   ├── 01_preparacao_dos_dados.ipynb
│   ├── 02_analise_exploratoria.ipynb
│   ├── 03_reducao_de_dimensionalidade.ipynb
│   ├── 04_aprendizado_de_maquina.ipynb
│   └── 05_redes_neurais.ipynb
├── report/
│   └── Relatório completo — Padrões municipais e resultados educacionais (IDEB 2023) (1).docx
├── requirements.txt
└── README.md
```

O arquivo `ibge_escolaridade_censo_2022.csv` é necessário para reproduzir a análise de escolaridade adulta descrita no relatório. Ele não é utilizado pelos notebooks 01 a 05 enviados atualmente.

A pasta `data/processed/` é criada e preenchida pelos notebooks. A pasta `figures/` pode ser usada para guardar figuras exportadas.

## Instalação

Crie e ative um ambiente virtual na pasta principal do projeto:

```bash
python -m venv .venv
```

No Windows:

```bash
.venv\Scripts\activate
```

No Linux ou macOS:

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

O `requirements.txt` deve incluir `seaborn`, utilizado nos notebooks de análise exploratória, PCA e aprendizado de máquina.

## Execução

Abra o Jupyter a partir da pasta principal do projeto:

```bash
jupyter notebook
```

Execute os notebooks nesta ordem:

1. **Preparação dos dados:** carrega e integra os arquivos do IBGE e do INEP. Salva `educacao_municipios_2023.csv` e `brasil_em_dados_municipios.csv` em `data/processed/`.
2. **Análise exploratória:** examina as distribuições, os valores ausentes e as associações entre as variáveis.
3. **Redução de dimensionalidade:** aplica PCA às variáveis selecionadas. O IDEB não participa do cálculo dos componentes.
4. **Aprendizado de máquina:** compara o modelo de referência, KNN, árvore de decisão, Random Forest e Gradient Boosting. Salva `resultados_modelos_classicos.csv` em `data/processed/`.
5. **Redes neurais:** treina e avalia uma rede MLP e compara seu resultado com os modelos clássicos. Por isso, execute antes o notebook 04.

Os notebooks pressupõem que estão dentro da pasta `notebooks/`, pois utilizam caminhos relativos como `Path("..")`.

## Variáveis dos modelos

Nos notebooks 04 e 05 enviados, as variáveis preditoras são:

- logaritmo da população municipal;
- rendimento domiciliar per capita.

O IDEB é a variável-alvo e é separado em duas classes usando a mediana calculada no conjunto de treino. As notas e a taxa de aprovação não são utilizadas como preditoras nesses modelos.

## Tratamento e limitações

- Os valores ausentes são preservados na base integrada e tratados nas análises conforme as variáveis utilizadas.
- Não é feita imputação; cada análise utiliza os municípios completos nas variáveis necessárias.
- A classificação em duas classes simplifica o IDEB e perde diferenças entre valores.
- A divisão aleatória entre treino e teste avalia o desempenho dentro da distribuição geral dos municípios; não mede diretamente a capacidade de generalizar para uma região nova.
- Os resultados são observacionais e não permitem concluir que as variáveis socioeconômicas causem mudanças no IDEB.

## Relatório

O relatório completo está em `report/relatorio_completo_ideb_2023.docx`. Ele reúne a análise exploratória, a metodologia, os resultados e as limitações do estudo.

**Nota de reprodução:** o relatório também descreve uma análise com escolaridade adulta como terceira variável preditora. Essa etapa requer o arquivo `data/raw/ibge/ibge_escolaridade_censo_2022.csv` e versões dos notebooks 04 e 05 que incluam essa variável. Nos notebooks enviados atualmente, os modelos usam apenas população e renda.