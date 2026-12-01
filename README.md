# ⚡ Previsão de Carga Elétrica do SIN com Machine Learning

> **Weather, Calendar and Machine Learning in Forecasting the Hourly Load of the SIN**  
> Projeto acadêmico — Estatística Inferencial e Aprendizado de Máquina (AP2) | Ibmec Rio de Janeiro | 2026

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-blue) ![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-orange) ![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-purple) ![Time Series](https://img.shields.io/badge/Time%20Series-Forecasting-teal)

## 📌 Sobre o projeto

Este trabalho investiga a influência de fatores meteorológicos e de calendário sobre a carga elétrica horária dos quatro subsistemas do Sistema Interligado Nacional (SIN) brasileiro. A pesquisa combina Estatística Inferencial, Machine Learning e Inteligência Artificial para compreender padrões de demanda e estimar a carga das 24 horas do dia seguinte (*day-ahead forecasting*).

A análise integra dados públicos do Operador Nacional do Sistema Elétrico (ONS) e dados meteorológicos do Open-Meteo, baseados na reanálise ERA5, entre 2018 e 2026. São comparados modelos de Regressão Linear, Random Forest e XGBoost, com engenharia de atributos temporais, otimização de hiperparâmetros, análise de ablação e interpretabilidade com TreeSHAP.

**Principal resultado:** a inclusão de atributos de carga defasada reduziu entre 26% e 41% o MAPE do XGBoost em relação à configuração inicial, alcançando erros entre **1,92% e 3,36%** no período de teste retrospectivo, sob a hipótese de conhecimento perfeito das condições meteorológicas.

## 🎯 Objetivos

- Quantificar a associação entre temperatura, umidade, ondas de calor, calendário e carga elétrica.
- Investigar diferenças regionais entre os quatro subsistemas do SIN.
- Comparar modelos lineares e ensembles de árvores com uma referência ingênua (*naïve baseline*).
- Avaliar o impacto da engenharia de atributos e da otimização de hiperparâmetros.
- Medir a contribuição incremental das variáveis meteorológicas por meio de análise de ablação.
- Interpretar as previsões com SHAP e investigar os erros em condições específicas.

## 📊 Dados

| Fonte | Descrição |
|---|---|
| [ONS — Curva de Carga Horária](https://dados.ons.org.br/dataset/curva-carga) | Carga elétrica horária em MW médios |
| [Open-Meteo — Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Variáveis meteorológicas horárias da reanálise ERA5 |
| Calendário | Dias úteis, sábados, domingos, feriados nacionais e dias de ponte |

Os dados meteorológicos abrangem 27 cidades, agregadas por subsistema por meio de médias ponderadas pela população. Os quatro subsistemas analisados são Norte (N), Nordeste (NE), Sul (S) e Sudeste/Centro-Oeste (SE/CO).

O período vai de 01/01/2018 a 08/11/2026. Foram interpoladas 46 horas atípicas identificadas na etapa anterior do trabalho (AP1), todas dentro do período de treinamento.

## 🏗️ Pipeline metodológico

```mermaid
flowchart TD
    A[ONS: carga horária] --> D[Integração e tratamento]
    B[Open-Meteo: ERA5] --> D
    C[Calendário] --> D
    D --> E[EDA e engenharia de atributos]
    E --> F[Estatística inferencial]
    E --> G[Divisão temporal]
    G --> H[Baseline e regressão linear]
    G --> I[Random Forest e XGBoost]
    I --> J[Random Search e Early Stopping]
    H --> K[Avaliação fora da amostra]
    J --> K
    K --> L[Ablação e análise de erros]
    K --> M[TreeSHAP]
    F --> N[Discussão dos resultados]
    L --> N
    M --> N
```

## 🔬 Estatística inferencial

As análises foram realizadas por subsistema, com dados diários e carga relativa à média anual de cada região para reduzir a influência da tendência de crescimento. Foram considerados 3.234 dias, dos quais 2.195 dias úteis para as análises que restringem o tipo de dia.

| Técnica | Aplicação |
|---|---|
| ANOVA e Tukey | Comparação da carga entre faixas de temperatura e tipos de dia |
| ANOVA de Welch, Kruskal-Wallis e Fligner-Killeen | Verificação de resultados sob desigualdade de variâncias e avaliação da homogeneidade |
| Teste t de Welch e Mann-Whitney | Comparação de dias úteis com e sem ondas de calor |
| Teste t pareado | Comparação de abril e maio de 2020 com dias equivalentes de 2019 |
| Qui-quadrado e V de Cramér | Associação entre dias quentes e dias de carga elevada |
| Correlação de Spearman e transformação Z de Fisher | Associação com variáveis meteorológicas e intervalos de confiança |
| Wilcoxon pareado | Comparação dos erros diários dos modelos preditivos |
| Eta-quadrado, d de Cohen e Hodges-Lehmann | Magnitude das diferenças observadas |

Os testes utilizaram nível de significância de 5%. A interpretação priorizou também tamanhos de efeito e intervalos de confiança, considerando o tamanho das amostras e as limitações de dependência temporal.

## ⚙️ Engenharia de atributos

| Grupo | Atributos |
|---|---|
| Calendário | Hora, dia da semana, mês, feriados, dias de ponte |
| Meteorologia | Temperatura, temperatura aparente, umidade, precipitação, nebulosidade, radiação solar e vento |
| Temperatura derivada | Temperatura 3 h antes, média das últimas 24 h e máxima diária |
| Carga defasada | Carga de 24 h e 168 h antes, média das 24 h e desvio-padrão das 168 h terminando em t−24 |
| Análise descritiva | Quartis de temperatura e umidade, ondas de calor e sensação de abafamento |

### Tratamento da tendência de crescimento

Como modelos de árvores têm capacidade limitada de extrapolar valores além da faixa do alvo observada no treino, a variável-alvo foi definida relativamente ao nível recente de carga:

$$
y_t = \frac{C_t}{N_t}, \qquad N_t = \frac{1}{168}\sum_{k=24}^{191} C_{t-k}
$$

Em que $C_t$ é a carga horária e $N_t$ é a média das 168 horas disponíveis até t−24. A previsão em MW médios é recuperada multiplicando a previsão relativa por $N_t$. Os atributos de carga defasada também são normalizados por esse nível.

## 🕒 Validação temporal e disponibilidade de dados

| Conjunto | Período | Finalidade |
|---|---|---|
| Treino | 2018–2023 | Ajuste inicial e busca de hiperparâmetros |
| Validação | 2024 | Seleção das configurações |
| Teste | 01/01/2025–08/11/2026 | Avaliação final (16.248 horas por subsistema) |

As configurações finais foram reajustadas com dados de 2018–2024. O protocolo prevê a emissão das 24 previsões do dia D ao final de D−1. As janelas de carga terminam em t−24 ou antes; o lag de uma hora foi excluído por não estar disponível para todas as horas previstas.

**Ressalva importante:** os atributos meteorológicos utilizam observações retrospectivas ERA5 do dia previsto. Portanto, a avaliação pressupõe previsão meteorológica perfeita, e não reproduz integralmente as condições informacionais de um sistema operacional.

## 🤖 Modelos e hiperparâmetros

- **Naïve baseline:** carga da mesma hora da semana anterior.
- **Regressão Linear:** modelo de referência com atributos de calendário categóricos.
- **Random Forest:** ensemble de árvores implementado com `ranger`.
- **XGBoost:** gradient boosting de árvores regularizadas.

A busca aleatória avaliou 20 configurações por família de modelos de árvores no período de validação. Foi adotada uma configuração por família para os quatro subsistemas, selecionada pelo menor MAPE médio de validação.

| Parâmetro selecionado | Random Forest | XGBoost |
|---|---:|---:|
| Número de árvores | 500 | — |
| Variáveis por divisão | 7 | — |
| Tamanho mínimo do nó | 5 | — |
| Fração de amostragem | 0,632 | 0,6 (linhas e colunas) |
| Learning rate | — | 0,03 |
| Profundidade máxima | — | 8 |
| Min. child weight | — | 1 |
| Regularização L2 | — | 10 |
| Rounds | — | 256–1.022, definidos com early stopping |

## 📈 Resultados

### MAPE no conjunto de teste (%)

| Modelo | N | NE | S | SE/CO |
|---|---:|---:|---:|---:|
| Naïve | 3,14 | 3,89 | 7,09 | 5,34 |
| Regressão Linear | 3,20 | 4,60 | 7,33 | 4,54 |
| Regressão Linear + lags | 2,34 | 3,04 | 5,08 | 3,12 |
| Random Forest inicial | 2,61 | 3,75 | 4,88 | 3,31 |
| Random Forest otimizado | 2,61 | 3,75 | 4,87 | 3,31 |
| Random Forest otimizado + lags | 1,95 | **2,22** | 3,46 | 2,19 |
| XGBoost inicial | 2,60 | 3,79 | 4,92 | 3,26 |
| XGBoost otimizado | 2,53 | 3,76 | 4,86 | 3,28 |
| XGBoost otimizado + lags | **1,92** | 2,23 | **3,36** | **2,06** |

### Métricas complementares do XGBoost final

| Subsistema | MAE (MW médios) | RMSE (MW médios) | R² |
|---|---:|---:|---:|
| Norte | 163 | 214 | 0,934 |
| Nordeste | 293 | 393 | 0,920 |
| Sul | 464 | 653 | 0,945 |
| Sudeste/Centro-Oeste | 913 | 1.246 | 0,959 |

A engenharia de atributos proporcionou ganhos substancialmente superiores aos da otimização isolada de hiperparâmetros, que alterou o MAPE em menos de 0,1 ponto percentual nos modelos sem lags. Random Forest e XGBoost apresentaram desempenhos próximos após a inclusão da carga defasada.

## 🌡️ Principais descobertas estatísticas

- As faixas de temperatura máxima explicaram entre 44% e 52% da variação da carga diária relativa em dias úteis, conforme o eta-quadrado da ANOVA.
- Ondas de calor estiveram associadas a aumentos de 3,5 pontos percentuais no Norte e Nordeste, 11,2 no Sul e 9,1 no Sudeste/Centro-Oeste.
- Dias de ponte apresentaram carga próxima à dos sábados; o número reduzido de observações não permite concluir equivalência estatística.
- A associação entre umidade e carga variou regionalmente: no Norte, a correlação de Spearman foi −0,72.
- Em abril e maio de 2020, a carga em dias úteis caiu aproximadamente 6% a 13% em relação aos dias correspondentes de 2019.

## 🧪 Análise de ablação

O XGBoost foi reajustado com diferentes conjuntos de atributos para medir a contribuição incremental de cada grupo.

| Conjunto de atributos | N | NE | S | SE/CO |
|---|---:|---:|---:|---:|
| M0 — Calendário | 2,69 | 3,77 | 5,40 | 4,00 |
| M1 — M0 + carga defasada | 2,04 | 2,26 | 3,84 | 2,49 |
| M1 + temperaturas horárias | 1,93 | 2,24 | 3,55 | 2,06 |
| M1 + temperaturas diárias | 1,96 | 2,27 | 3,51 | 2,15 |
| M1 + todas as temperaturas | 1,92 | 2,25 | 3,43 | 2,07 |
| M2 — M1 + meteorologia | 1,92 | 2,23 | 3,36 | 2,06 |
| M2 sem temperaturas | 1,97 | 2,21 | 3,60 | 2,26 |

*Valores de MAPE (%) no teste.*

A meteorologia reduziu adicionalmente o erro em cerca de 13% no Sul e 17% no SE/CO, mas apresentou contribuição pequena no Nordeste. A temperatura foi o grupo meteorológico mais relevante. Os agregados diários de temperatura não foram consistentemente superiores às variáveis horárias, contrariando a hipótese inicial H3.

## 🔎 Explainable AI — SHAP

TreeSHAP foi utilizado para interpretar o XGBoost final, agrupando atribuições de variáveis correlacionadas. A carga defasada respondeu por aproximadamente 50%–60% das atribuições agregadas, o calendário por cerca de 25% e a meteorologia por 16%–24%.

No Sul, a contribuição da temperatura foi relativamente plana até cerca de 25 °C e cresceu acentuadamente acima desse nível, reproduzindo o padrão não linear encontrado na análise inferencial. SHAP descreve o comportamento do modelo, não relações causais. A ablação complementa essa análise ao medir o valor incremental da informação.

## 📉 Análise de erros

- Feriados foram especialmente difíceis, com MAPE entre 39% e 74% acima do observado em dias úteis.
- Sem informações meteorológicas, o modelo subestimou picos de carga em ondas de calor no Sul.
- Na maior onda de calor do teste no Sul, a inclusão da meteorologia reduziu o MAPE de 3,6% para 2,5%.
- A superestimação diurna no Nordeste apresentou padrões compatíveis com o crescimento da geração solar distribuída, mas a evidência é indireta.

## 🛠️ Tecnologias

| Categoria | Ferramentas e técnicas |
|---|---|
| Linguagem | R |
| Manipulação de dados | data.table |
| Visualização | ggplot2 |
| Machine Learning | ranger, xgboost, regressão linear |
| Avaliação | MAPE, MAE, RMSE, R², MPE, validação temporal |
| Estatística | Testes de hipóteses, correlação, tamanhos de efeito |
| Interpretabilidade | TreeSHAP e análise de ablação |

## 🚀 Reprodutibilidade e execução

A implementação foi realizada em R. Os principais pacotes identificados no artigo podem ser instalados com:

```r
install.packages(c("data.table", "ggplot2", "ranger", "xgboost"))
```

Para reproduzir os experimentos, obtenha os dados históricos nas fontes indicadas, organize as séries horárias por subsistema, aplique o tratamento e a engenharia de atributos documentados no artigo e respeite a divisão temporal estabelecida. Execute os scripts de estatística, treinamento e avaliação na ordem metodológica descrita acima.

> As versões exatas das dependências, os nomes dos scripts e os comandos completos de execução devem ser acrescentados quando os arquivos de implementação estiverem disponíveis. A instalação acima identifica os pacotes principais, não constitui um ambiente de reprodução integral validado.

## 📂 Estrutura sugerida do repositório

```text
.
├── README.md
├── Artigo_Projeto_ML_2026-02.pdf
├── data/       # Dados ou instruções para obtenção
├── scripts/    # Preparação, estatística, treinamento e avaliação em R
├── results/    # Métricas e tabelas
└── figures/    # Visualizações e gráficos SHAP
```

A estrutura acima é uma proposta de organização; ajuste os caminhos conforme os arquivos efetivamente publicados.

## ⚠️ Limitações e trabalhos futuros

- Uso de meteorologia observada retrospectivamente: avaliar previsões meteorológicas arquivadas e disponíveis no instante de emissão.
- Autocorrelação diária e múltiplos testes: considerar métodos de inferência robustos à dependência temporal e correções para comparações múltiplas.
- Um único corte temporal principal: ampliar a avaliação com validação walk-forward.
- Limiares de ondas de calor e quartis descritivos incluem parte do teste, embora não tenham sido utilizados como entradas dos modelos.
- Incorporar feriados regionais e férias coletivas, além de corrigir distorções do nível recente de carga em semanas com feriados.
- Avaliar um modelo unificado para os quatro subsistemas.
- Dados mais recentes do ONS podem ser preliminares; 2026 está incompleto.

## 📝 Artigo acadêmico

**Weather, Calendar and Machine Learning in Forecasting the Hourly Load of the SIN**

[Consultar artigo em PDF](./Artigo_Projeto_ML_2026-02.pdf)

O artigo apresenta a fundamentação teórica, o protocolo experimental, as tabelas de resultados, os gráficos de análise de erros, a análise SHAP e a discussão das ameaças à validade.

## 👥 Autores

- Viktor Mayer
- Tiago Macedo
- Enzo Guedes
- Gabriel Couto

Ibmec Rio de Janeiro — Ciência de Dados e Inteligência Artificial.

## 📚 Referências principais

- Hong, T.; Fan, S. (2016). *Probabilistic electric load forecasting: A tutorial review*. International Journal of Forecasting.
- Breiman, L. (2001). *Random forests*. Machine Learning.
- Chen, T.; Guestrin, C. (2016). *XGBoost: A scalable tree boosting system*. ACM SIGKDD.
- Hyndman, R. J.; Athanasopoulos, G. (2021). [Forecasting: Principles and Practice](https://otexts.com/fpp3), 3ª edição.
- Bergstra, J.; Bengio, Y. (2012). *Random search for hyper-parameter optimization*. Journal of Machine Learning Research.
- Lundberg, S. M.; Lee, S.-I. (2017). *A unified approach to interpreting model predictions*. NeurIPS.
- Lundberg, S. M. et al. (2020). *From local explanations to global understanding with explainable AI for trees*. Nature Machine Intelligence.
- Hersbach, H. et al. (2020). *The ERA5 global reanalysis*. Quarterly Journal of the Royal Meteorological Society.

A bibliografia completa está disponível no artigo acadêmico.

## 📌 Conclusão

O estudo evidencia a importância da engenharia de atributos temporais na previsão de carga elétrica, assim como a contribuição regionalmente variável da temperatura. A integração de estatística inferencial, modelagem preditiva, análise de ablação e SHAP permite avaliar não apenas o desempenho dos modelos, mas também os padrões aprendidos e suas limitações. Os resultados constituem uma avaliação acadêmica retrospectiva, não uma validação de desempenho em produção.
