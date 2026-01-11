# DataSUS Analytics - Espírito Santo (2019-2024)

[![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success)]()
[![Tools](https://img.shields.io/badge/Tools-Python%20|%20Polars%20|%20PowerBI|%20BigQuery-blue)]()

> **Projeto de Business Intelligence e Engenharia de Dados** focado na análise de internamentos hospitalares do SUS no estado do Espírito Santo, entre 2019 a 2024, com ênfase no impacto da COVID-19.

---

## 📋 Sobre o Projeto

Este projeto implementa um pipeline completo de dados (ETL) e um dashboard interativo para analisar o cenário da saúde pública no Espírito Santo. O objetivo é transformar dados brutos e complexos do DataSUS (arquivos **`.dbf`**) em insights acionáveis sobre internamentos, custos, mortalidade e gestão hospitalar.

### 🎯 Objetivos Principais
- Processar grandes volumes de dados da saúde pública.
- Monitorar a evolução da COVID-19 e outras patologias.
- Analisar a eficiência e os custos da rede hospitalar (CNES).
- Fornecer visualizações claras para tomada de decisão.


## ⚙️ Pipeline ETL - Arquitetura de Medalhão

**1. Landing Area (Dados Brutos)**: Conversão de arquivos DBF (DataSUS) para CSV
**2. Bronze Area (Dados Estruturados)**: Conversão CSV → Parquet para melhor otimização de armazenamento e performance
**3. Silver Area (Dados Transformados)**: Limpeza e padronização; agregações e métricas calculadas; dados prontos para análise
**4. BigQuery (Data Warehouse)**: Carga dos dados tratados e disponibilização para análises avançadas

## 🛠️ Tecnologias

- **Python** 3.10+
- **Polars** - Manipulação de dados
- **DBFRead** - Leitura de arquivos DBF
- **Jupyter Notebook** - Desenvolvimento de notebooks
- **Power BI** - Visualização de dados
- **Google BigQuery** - Data Warehouse

## 📦 Instalação

```bash
# Clone o repositório
git clone <repository-url>
cd datasus-covid

# Crie um ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Instale as dependências
pip install -r requirements.txt
```

## 📊 Power BI

![Primeira Página - Análise Geral](dashboard/imgs/geral.png)

- **Fonte:** DataSUS - Sistema de Informação em Saúde
- **Escopo:** Dados de Internamento do estado do Espírito Santo
- **Formato original:** DBF (dBase)
- **Número de páginas:** 5
- **Link de acesso**: [power_bi_datasus_espirito_santo](https://https://github.com/nv-bel/datasus-covid/raw/refs/heads/main/dashboard/datasus_espirito_santo.pbix)

### Análises do dashboard

#### **1. Geral**

* **KPIs:** Total de internamentos, taxa de recuperação e custo total acumulado.
* **Evolução Temporal:** Gráfico de linha mostrando a tendência de internamentos por ano (2019-2024)
* **Perfil Demográfico:** Distribuição por sexo e pirâmide etária de internamentos.
* **Geografia:** Top 7 municípios com maior volume, liderado por Vitória e Vila Velha.
* **Classificação CID:** Ranking dos principais capítulos da CID, com destaque para Gravidez, Parto e Puerpério.

#### **2. Geral - Óbitos**

- **KPIs:** Custo total de óbitos e tempo médio até o óbito
- **Grupos de Risco:** Identificação de óbitos por perfil.
- **Causas Principais (CID):** Top 5 causas de óbito, liderado por Infecção por Coronavírus e Septicemia.
- **Mapa de Calor:** Visualização geográfica da concentração de óbitos no estado.

#### **3. COVID-19**

* **KPIs Específicos:** Total de internamentos por COVID, óbitos e custo total da pandemia.
* **Letalidade:** Taxa de mortalidade específica de 20,5%.
* **Evolução x Óbitos:** Comparativo entre o volume de internações e a curva de mortalidade ao longo dos anos da pandemia.
* **Municípios Críticos:** Ranking de cidades com maior impacto, com Serra e Vila Velha no topo.

#### **4. Procedimentos e Comorbidades**

* **KPIs de Eficiência:** Quantidade de procedimentos distintos, total de óbitos, média de dias de internação e taxa de mortalidade.
* **Volume de Procedimentos:** Ranking detalhado dos procedimentos mais realizados
* **Comorbidades:** Gráfico de rosca identificando a presença de doenças pré-existentes como Câncer, Diabetes e Hipertensão nos pacientes internados.
* **Filtros Dinâmicos:** Segmentação por presença de HIV, Covid, Doenças Cardíacas, entre outras

#### **5. CNES - Gestão dos Estabelecimentos de Saúde**

* **KPIs de Rede:** 82 estabelecimentos em funcionamento monitorados.
* **Concentração por CNES:** Treemap mostrando quais unidades hospitalares (identificadas pelo código CNES) absorvem o maior volume de internamentos.
* **Distribuição Geográfica:** Quantidade de unidades de saúde por município.
* **Desempenho por Unidade:** Gráfico de rosca detalhando a participação de cada CNES no total de óbitos registrados
