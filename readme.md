### 🍷 Wine Quality Prediction using Random Forest Optimization



Este projeto foi desenvolvido como parte do **Módulo 32** e consiste na construção e otimização de um modelo de Machine Learning focado na **classificação multiclasse** para prever a pontuação de qualidade de vinhos tintos com base em suas características físico-químicas.



\---



##### 📊 Sobre a Base de Dados



O conjunto de dados utilizado é o *winequality-red.csv*, contendo **1.599 registros** de avaliações sensoriais e propriedades químicas de vinhos.



##### Características analiticamente mapeadas (Features):



* Fixed Acidity / Volatile Acidity / Citric Acid: Indicadores de acidez.
* Residual Sugar: Açúcar residual pós-fermentação.
* Chlorides: Nível de cloretos (salinidade).
* Free / Total Sulfur Dioxide:\*\* Dióxido de enxofre (conservantes/antioxidantes).
* Density / pH: Densidade e nível de acidez/alcalinidade.
* Sulphates: Quantidade de sulfatos adicionados.
* Alcohol: Teor alcoólico.



###### Variável Alvo (Target):

* Quality: Pontuação sensorial do vinho, variando em uma escala de 0 a 10 (na base prática, concentrada entre as notas 3 e 8).



\---



##### 🛠️ Etapas do Projeto



O desenvolvimento do pipeline de dados seguiu os seguintes passos estruturados:



1\.  **Pré-processamento e Análise Exploratória (EDA)**:

&#x20;   - Verificação de tipos de dados (majoritariamente *float64* com o target em *int64*).

&#x20;   - Tratamento e constatação de ausência de dados faltantes (N*ull*/*NaN*).

&#x20;   - Análise descritiva e plotagem de **Boxplots** para identificação visual de outliers e distribuições.

2\.  **Tratamento de Desbalanceamento (SMOTE):**

&#x20;   - A base original possuía forte concentração de vinhos nas notas intermediárias (5 e 6).

&#x20;   - Para evitar que o modelo ficasse "viciado" em classes majoritárias, aplicou-se a técnica **SMOTE** (Synthetic Minority Over-sampling Technique) para gerar amostras sintéticas e equilibrar o peso de aprendizado para todas as notas.

3\.  **Modelagem e Otimização:**

&#x20;   - Divisão clássica em dados de treino e teste.

&#x20;   - Utilização do algoritmo **Random Forest Classifier**.

&#x20;   - Ajuste de hiperparâmetros por meio de busca aleatória cruzada (**RandomizedSearchCV**) visando maximizar as métricas de Precision e Recall.



\---



##### 📈 Resultados Obtidos



O modelo final refinado e balanceado alcançou uma performance consistente:

* **Acurácia Final:** *62.50%*
* **Matriz de Confusão:** Avaliada graficamente através de um mapa de calor (*seaborn.heatmap*) para compreender erros e acertos em cada faixa de nota.



\---



##### 🚀 Como Executar o Projeto



###### **Pré-requisitos:**



Certifique-se de ter o Python 3.x instalado e as seguintes bibliotecas:

bash

pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn

