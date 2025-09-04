# 📊 Checkpoint 01 – Data Science e Machine Learning no Python e Orange Data Mining

Este repositório contém as soluções para o **Checkpoint 01** da disciplina de *Data Science e Machine Learning*.  
A atividade foi dividida em etapas, explorando análise de dados, visualizações, séries temporais, redução de dimensionalidade e modelos de Machine Learning supervisionados e não supervisionados.

---

## 📌 Estrutura do Trabalho
O trabalho foi dividido em **35 itens** (20 do primeiro dataset e 15 do segundo dataset), cobrindo:

- Carregamento e limpeza dos dados
- Análise exploratória
- Séries temporais
- Normalização e escalonamento
- PCA (Análise de Componentes Principais)
- Modelagem (Regressão Linear, Regressão Polinomial, Random Forest)
- Clustering (K-Means)
- Classificação binária (Logistic Regression, Random Forest Classifier)

---

## 📂 Datasets Utilizados

### 1. Individual Household Electric Power Consumption
- **Fonte**: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/individual+household+electric+power+consumption)  
- **Descrição**:  
  Contém medições de consumo de energia elétrica em uma residência entre **2006 e 2010**, em intervalos de **1 minuto**.  
- **Atributos principais**:
  - `Global_active_power` (kW) → potência ativa global consumida.  
  - `Global_reactive_power` (kW) → potência reativa global.  
  - `Voltage` (V) → tensão elétrica.  
  - `Global_intensity` (A) → corrente global.  
  - `Sub_metering_1`, `Sub_metering_2`, `Sub_metering_3` → consumo de energia em três subcircuitos específicos da casa.  
- **Tarefas realizadas**:
  - Análise exploratória
  - Séries temporais por hora, dia, mês
  - Normalização (Min-Max Scaling)
  - Clustering (K-Means)
  - Regressão Linear e Polinomial
  - Decomposição de séries temporais

---

### 2. Appliances Energy Prediction Dataset
- **Fonte**: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction)  
- **Descrição**:  
  Contém **27 variáveis** (ambientes internos e externos) usadas para prever o consumo de energia de eletrodomésticos em uma residência.  
  O período de coleta é de **4,5 meses em 2016** (de janeiro a maio), com registros em intervalos de **10 minutos**.  
- **Atributos principais**:
  - `Appliances` (Wh) → consumo de energia dos eletrodomésticos (variável alvo).  
  - `lights` → consumo de energia em iluminação.  
  - `T1, T2, …, T9` → temperaturas em diferentes locais da casa.  
  - `RH_1, RH_2, …, RH_9` → umidades relativas em diferentes locais.  
  - `T_out`, `RH_out` → temperatura e umidade externa.  
  - `Press_mm_hg` → pressão atmosférica.  
  - `Windspeed`, `Visibility` → variáveis climáticas.  
  - `Tdewpoint` → ponto de orvalho.  
- **Tarefas realizadas**:
  - Análise exploratória
  - Correlação entre variáveis ambientais e consumo
  - Normalização dos dados
  - PCA e visualização de clusters
  - Modelagem preditiva (Regressão Linear Múltipla, Random Forest Regressor)
  - Clustering (K-Means)
  - Classificação binária (alto vs baixo consumo)
  - Avaliação de modelos (accuracy, precision, recall, F1-score)

---

## 🚀 Como Executar
1. Clone o repositório ou abra os notebooks no Google Colab.  
2. Baixe os datasets dos links oficiais e coloque-os no diretório de trabalho.  
   - `household_power_consumption.txt`  
   - `energydata_complete.csv`  
3. Execute as células passo a passo conforme indicado em cada notebook.

---

## 📑 Entrega
- O trabalho cobre todos os itens solicitados no enunciado (1–35).  
- Contém análises, visualizações, comparações entre modelos e interpretação dos resultados.  
- O README descreve os datasets e orienta a execução dos códigos.

---
