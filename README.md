# MVP — Análise Exploratória e Pré-Processamento: Air Quality (UCI) 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bGOSNj9gGRmxaNTd6J3GLkDM8wd0Bd9I?usp=sharing) ![Python Version](https://img.shields.io/badge/python-3.10%2B-blue) ![License](https://img.shields.io/badge/license-CC%20BY%204.0-green) 

--- 

## 📌 Visão Geral do Projeto 

Este projeto apresenta um estudo completo de **Análise Exploratória de Dados (EDA)** e **Pré-Processamento** sobre o *Air Quality Dataset*, disponibilizado pelo repositório *UCI Machine Learning Repository*. 

O objetivo principal é investigar o comportamento de sensores químicos de óxidos metálicos e a dinâmica de emissão de poluentes atmosféricos em uma área urbana com alto tráfego veicular na Itália (Roma), ao longo de 12 meses (março/2004 a abril/2005). 

* **Unidade de Observação:** Média horária de resposta de 5 sensores químicos e medições de referência (*GT*) obtidas por uma estação certificada de monitoramento ambiental (totalizando 9.358 instâncias e 15 atributos). 
* **Escopo Técnico:** Validação de hipóteses investigativas via gráficos e estatística inferencial (ANOVA + Teste de Tukey), além do registro fundamentado de decisões de preparação de dados. 

--- 

## 🎯 Hipóteses Investigadas 

* **H1 (Dimensão Temporal):** As concentrações de poluentes veiculares (como `CO` e `NO2`) e as respostas dos sensores associados apresentam picos de concentração alinhados aos horários de maior tráfego urbano ao longo do dia. 

* **H2 (Influência Ambiental):** A variação da temperatura (`T`) e da umidade relativa (`RH`) altera a sensibilidade e a resposta dos sensores metálicos em relação às medições de referência, influenciando o acúmulo de poluentes na atmosfera. 


--- 

## 🛠️ Decisões de Pré-Processamento (D1 a D3) 
* **D1 — Estratégias de imputação:** Comparou-se a **imputação global por média** contra a **interpolação temporal linear**, optando-se pela interpolação por preservar a continuidade contínua da série horária sem distorcer o desvio-padrão. 
* **D2 — Engenharia de Atributos Temporais:** Extração dos componentes `Hour` (0 a 23) e `Month` (1 a 12), para tranformação dos pares Seno e Cosseno. 
* **D3 — Padronização de Escala:** Aplicação de padronização (StandardScaler) para neutralizar as diferenças entre unidades de medida com ordens de grandeza distintas. 

--- 

## 🚀 Como Executar o Projeto
1. Acesse o notebook diretamente no Google Colab através do badge no topo deste documento. 
2. Certifique-se de que todas as células sejam executadas na ordem sequencial. 
3. A semente aleatória foi fixada em `SEED = 42` em todas as etapas que exigem amostragem, garantindo reprodutibilidade exata dos resultados. 

--- 

## 👤 Autoria e Licença 

* **Autor:** Pedro Benevides 
* **Fonte dos Dados:** *UCI Machine Learning Repository — Air Quality Dataset* 
* **Licença:** Este projeto está sob a licença *Creative Commons Attribution 4.0 International (CC BY 4.0)*.
