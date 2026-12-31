# Detecção de Fraude em Cartão de Crédito com Modelos Avançados de Classificação

Este repositório contém uma solução ponta a ponta para a detecção de fraudes em transações de cartão de crédito. Com base em dados reais altamente desbalanceados, estruturamos uma pipeline rigorosa para comparar múltiplos algoritmos, ajustar limiares de decisão críticos e explicar as predições de forma transparente usando valores SHAP.

## 📌 Sumário Executivo
1. **O Desafio do Desbalanceamento**: Por que a acurácia é uma métrica ilusória aqui.
2. **Preparação de Dados**: Engenharia de atributos estruturada.
3. **Comparação de Modelos**: Resultados detalhados obtidos e o gráfico de comparação.
4. **Otimização & Novo Modelo (LightGBM)**: Otimização orientada ao Recall e novas técnicas.
5. **Limiar Personalizado & Explicabilidade (SHAP)**: Trade-offs práticos de decisão de negócios.
6. **Diferenciais da Nossa Abordagem (vs. Abordagem Base)**.

---

## 1. O Desafio do Desbalanceamento
No dataset analisado, apenas **0.17%** das transações representam fraudes. Se criássemos um classificador ingênuo que rotulasse toda e qualquer transação como legítima (classe 0), teríamos uma acurácia de **99.83%**.

No entanto, este modelo deixaria passar 100% das fraudes. Portanto, focamos nossas avaliações em:
- **Recall (Sensibilidade)**: A proporção de fraudes reais que conseguimos detectar.
- **Precision (Precisão)**: O percentual de alarmes gerados que de fato eram fraudes reais.
- **F1-Score**: Média harmônica entre Precisão e Recall.
- **PR AUC**: Métrica ideal para dados extremamente desproporcionais.

## 2. Engenharia e Preparação dos Dados
* **Normalização Logarítmica (`Amount_log`)**: Aplicada na coluna `Amount` para suavizar a distribuição cauda-longa dos valores transacionados.
* **Padronização (`StandardScaler`)**: Transformação aplicada para garantir média zero e variância unitária, evitando distorções nos coeficientes.
* **Validação Cruzada Estratificada**: Divisão treino/teste mantendo os 0.17% de fraudes em ambas as partições.

## 3. Desempenho e Comparação dos Modelos (Resultados Reais)

Abaixo estão as métricas reais obtidas na execução da nossa esteira de modelagem:

| Modelo | Precision (Classe 1) | Recall (Classe 1) | F1-Score (Classe 1) | Observações / Configurações |
| :--- | :---: | :---: | :---: | :--- |
| **Regressão Logística (Baseline)** | 0.87 | 0.66 | 0.75 | Limite máximo padrão alcançado sem convergência completa |
| **Random Forest** | 0.84 | 0.76 | 0.79 | `class_weight='balanced'` e profundidade = 10 |
| **Pipeline + Reg. Logística (Limiar 0.3)** | 0.79 | 0.66 | 0.72 | Ajuste de limiar manual para maior segurança |
| **XGBoost (GridSearchCV)** | 0.58 | **0.83** | 0.68 | Otimizado sistematicamente via GridSearchCV pelo Recall |
| **LightGBM (Novo Modelo)** | 0.24 | 0.76 | 0.37 | Leve e extremamente veloz, ótimo recall nativo |

### Gráfico Comparativo de Desempenho (Recall)
Para facilitar a visualização do poder de detecção de cada classificador, geramos e incluímos o gráfico comparativo no repositório:

![Comparativo de Recall](assets/comparativo_recall.png)

## 4. Ajuste Fino de Hiperparâmetros (GridSearchCV)
Utilizando o `GridSearchCV` focado na otimização do **Recall**, o XGBoost foi ajustado para encontrar a melhor combinação de parâmetros: `{'learning_rate': 0.1, 'max_depth': 3, 'scale_pos_weight': 50}`. Isso permitiu aumentar drasticamente o Recall para **0.83**, reduzindo significativamente as fraudes não detectadas.

## 5. Limiar de Decisão Personalizado & SHAP (Explicabilidade)
* **Limiar de 0.3**: Reduzimos o limiar padrão de probabilidade de 0.5 para 0.3 na Regressão Logística para interceptar transações suspeitas preventivamente.
* **Explicabilidade com SHAP**: Identificamos que as variáveis `V9`, `V10` e `V14` possuem o maior impacto no modelo, onde valores atípicos influenciam sistematicamente a atribuição do escore de fraude.

![Gráfico SHAP](assets/shap_summary.png)

## 6. O que Mudamos em Relação ao Pipeline Base da Expert
1. **Inclusão do LightGBM**: Novo classificador ágil adicionado para aumentar a robustez comparativa.
2. **Otimização Automática**: Substituição de ajustes manuais por busca sistemática em grade via `GridSearchCV` focando na otimização da métrica Recall.


