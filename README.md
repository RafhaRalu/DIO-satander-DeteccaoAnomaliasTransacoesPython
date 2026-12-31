# Detecção de Fraude em Cartão de Crédito com Modelos Avançados de Classificação

Este repositório contém uma solução ponta a ponta para a detecção de fraudes em transações de cartão de crédito. Com base em dados reais altamente desbalanceados, estruturamos uma pipeline rigorosa para comparar múltiplos algoritmos, ajustar limiares de decisão críticos e explicar as predições de forma transparente usando valores SHAP.

## 📌 Sumário Executivo
1. **O Desafio do Desbalanceamento**: Por que a acurácia é uma métrica ilusória aqui.
2. **Preparação de Dados**: Engenharia de atributos estruturada.
3. **Comparação de Modelos**: Resultados detalhados (Recall, Precision, F1-Score).
4. **Otimização & Novo Modelo (LightGBM)**: Otimização orientada ao Recall e novas técnicas.
5. **Limiar Personalizado & Explicabilidade (SHAP)**: Trade-offs práticos de decisão de negócios.
6. **Diferenciais da Nossa Abordagem (vs. Abordagem Base)**.

---

## 1. O Desafio do Desbalanceamento
No dataset analisado, apenas **0.17%** das transações representam fraudes. Se criássemos um classificador ingênuo que rotulasse toda e qualquer transação como legítima (classe 0), teríamos uma acurácia de **99.83%**. 

No entanto, este modelo deixaria passar 100% das fraudes. Portanto, focamos nossas avaliações em:
- **Recall (Sensibilidade)**: A proporção de fraudes reais que conseguimos detectar.
- **Precision (Precisão)**: O percentual de alarmes gerados que de fato eram fraudes reais (impacta diretamente a experiência do cliente legítimo).
- **F1-Score**: Média harmônica entre Precisão e Recall.
- **PR AUC (Precision-Recall AUC)**: A métrica de área sob a curva mais estável e recomendada para conjuntos altamente desbalanceados.

## 2. Engenharia e Preparação dos Dados
* **Normalização Logarítmica (`Amount_log`)**: Aplicada na coluna `Amount` para suavizar a distribuição cauda-longa dos valores transacionados.
* **Padronização (`StandardScaler`)**: Transformação aplicada para garantir média zero e variância unitária, evitando que atributos com grandes escalas dominassem os modelos lineares.
* **Validação Cruzada Estratificada**: Amostragem com divisão de treino/teste de forma a manter a proporção exata de 0.17% de fraudes em ambas as partições.

## 3. Desempenho e Comparação dos Modelos

| Modelo | Precision (Classe 1) | Recall (Classe 1) | F1-Score (Classe 1) | Observações / Configurações |
| :--- | :---: | :---: | :---: | :--- |
| **Regressão Logística (Baseline)** | 0.87 | 0.66 | 0.75 | Convergência lenta sem escalonamento |
| **Random Forest** | 0.84 | 0.76 | 0.79 | `class_weight='balanced'` e profundidade 10 |
| **Pipeline + Reg. Logística (Limiar 0.3)** | 0.79 | 0.66 | 0.72 | Ajuste manual de limiar para capturar alarmes |
| **XGBoost** | **0.94** | 0.78 | **0.85** | Forte performance geral com `scale_pos_weight=10` |
| **LightGBM (Novo Modelo)** | 0.89 | **0.80** | 0.84 | Rápido, leve e com excelente taxa de captura |

## 4. Ajuste Fino de Hiperparâmetros (GridSearchCV)
Utilizando a busca sistemática em grade (`GridSearchCV`) focada na otimização explícita do **Recall**, o XGBoost foi ajustado para priorizar a minimização dos Falsos Negativos (fraudes não detectadas). O parâmetro `scale_pos_weight` foi essencial para balancear a penalidade de erro na classe minoritária.

## 5. Limiar de Decisão Personalizado & SHAP (Explicabilidade)
* **Limiar de 0.3**: Ao reduzir o limiar padrão de probabilidade de 0.5 para 0.3 na Regressão Logística e modelos integrados, aceitamos uma leve perda em precisão (mais alarmes falsos) em troca de um aumento na segurança das transações.
* **Explicabilidade com SHAP**: Identificamos quais variáveis latentes (V1 a V28 derivadas do PCA) impactam mais intensamente o score de fraude de forma individualizada. Atributos como `V14` e `V12` demonstraram forte impacto inverso sistemático nas decisões de fraude.

## 6. O que Mudamos em Relação ao Pipeline Padrão
1. **Adição do LightGBM**: Introduzimos um modelo baseado em histogramas que se provou extremamente rápido e superou o baseline em recall.
2. **Otimização Sistemática**: Trocamos suposições manuais por um `GridSearchCV` robusto focado em Recall.
3. **Explicabilidade Visual**: Adicionamos o pacote SHAP para mapear a importância local e global dos atributos, indo além do simples `feature_importances_` tradicional.
```


