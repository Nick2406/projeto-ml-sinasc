# Previsão de baixo peso ao nascer — SINASC São Paulo 2024

Projeto Acadêmico da disciplina **Aprendizagem de Máquina (ADS033)** — IESB, 2026/2.
**Autor:** Nícolas Ferreira Vital.

## Problema

Prever, com informações disponíveis **durante a gestação**, se um recém-nascido terá **baixo peso ao nascer**
(menos de 2.500 g, critério da OMS), para apoiar a priorização do acompanhamento pré-natal.
Também identificar, por agrupamento, **perfis de gestantes**.

- **Tarefa supervisionada:** classificação binária (`BAIXO_PESO` = 1 ou 0).
- **Tarefa não supervisionada:** agrupamento com k-means.

## Base de dados

| Item | Descrição |
|---|---|
| Fonte | SINASC (Sistema de Informações sobre Nascidos Vivos), dados abertos da Secretaria Municipal da Saúde de São Paulo |
| Página | https://prefeitura.sp.gov.br/web/saude/w/epidemiologia_e_informacao/nascidos_vivos/306422 |
| Arquivo | `DNRE2024.csv`: nascidos vivos de mães residentes no município de São Paulo em 2024 |
| Tamanho | 120.786 registros × 37 atributos (13 usados como preditores) |
| Alvo | `BAIXO_PESO`: 10,3% dos nascimentos (classes desbalanceadas) |

O arquivo de dados **não está no repositório**: ele é obtido como descrito no notebook 00.

## Como reproduzir

1. Baixe o `DNRE2024.csv` pela página acima. O download automático é bloqueado pelo servidor (erro 403).
2. Salve o arquivo no Google Drive em `MyDrive/projeto_am_sinasc/dados/DNRE2024.csv`.
3. Abra os notebooks no Google Colab **na ordem numérica**. Cada notebook monta o Drive,
   lê o resultado do anterior e salva o seu.
4. Execute cada um com **Ambiente de execução → Reiniciar sessão e executar tudo**.

Semente fixa em todos os notebooks (`SEED = 42`): os resultados são reproduzíveis.
Versões das bibliotecas em `requirements.txt`.

## Estrutura

| Notebook | Conteúdo |
|---|---|
| `00_obtencao_dados` | Documentação da obtenção dos dados |
| `01_eda` | Ficha da base, seleção de variáveis, códigos de "ignorado", auditoria de consistência, 6 gráficos com leitura |
| `02_preprocessamento` | Tratamento das inconsistências, separação treino/teste estratificada, pré-processador em Pipeline, baselines e escolha da métrica |
| `03_agrupamento` | k-means: escolha do k (cotovelo, silhueta e Davies–Bouldin) e interpretação de 5 perfis de gestantes |
| `04_arvore` | Árvore de decisão: curva de profundidade e 3 regras traduzidas para o domínio |
| `05_knn_naive_bayes` | kNN (escolha do k) e Naive Bayes (Gaussiano × Bernoulli, independência condicional) |
| `06_rede_neural` | Rede neural (MLP): curvas de perda, diagnóstico de sobreajuste |
| `07_comparacao_final` | Validação cruzada de todos os modelos, escolha do limiar, avaliação única no teste, recomendação, importância dos atributos, limitações e riscos |

## Principais decisões

- **Sem vazamento de dados:** só entram variáveis conhecidas antes do parto. Semanas de gestação, Apgar,
  tipo de parto e anomalias foram excluídos. Todo o pré-processamento fica dentro de Pipelines,
  ajustado apenas nos dados de treino.
- **Códigos de "ignorado"** (9, 99) tratados como ausentes. Registros impossíveis
  (ex.: mais partos do que gestações) tiveram os campos afetados marcados como ausentes.
- **Protocolo:** 75% treino / 25% teste, estratificado. Escolhas de modelo, hiperparâmetros e limiar
  feitas com validação cruzada estratificada de 5 dobras no treino. **O teste foi usado uma única vez.**
- **Métrica:** a acurácia não serve (um modelo que nunca acusa baixo peso tem 89,7%).
  O falso negativo é o erro mais grave, então as métricas principais são **revocação, F1 e AUC**.

## Resultados

### Agrupamento (k = 5)
Cinco perfis de gestantes. Os dois de maior risco: **pré-natal tardio** (início no 5º mês, cerca de 6 consultas,
14% de baixo peso) e **histórico de perdas fetais** (13%), contra 10,3% na população.

### Modelos supervisionados (conjunto de teste)

| Modelo | AUC | Precisão | Revocação | F1 | Acurácia |
|---|---|---|---|---|---|
| Baseline (classe majoritária) | 0,500 | 0,000 | 0,000 | 0,000 | 0,897 |
| Árvore de decisão (prof. 5) | 0,735 | 0,331 | 0,410 | 0,367 | 0,854 |
| kNN (k = 201) | 0,722 | 0,264 | 0,427 | 0,326 | 0,818 |
| Naive Bayes (Bernoulli) | 0,731 | 0,302 | 0,422 | 0,352 | 0,840 |
| Rede neural (16 neurônios) | **0,751** | **0,335** | **0,432** | **0,377** | 0,853 |

Na validação cruzada, as AUCs variaram entre 0,712 e 0,738, com desvio de no máximo 0,004.

### Recomendação

**Árvore de decisão.** A rede neural teve o melhor desempenho, mas a vantagem é pequena
(2 pontos percentuais de revocação). A árvore explica cada alerta com uma regra legível, o que permite
ao profissional de saúde entender e auditar o motivo da sinalização.

## Limitações

- É uma ferramenta de **apoio à triagem**, não de diagnóstico: encontra cerca de 4 em cada 10 casos de baixo peso.
- A base não tem variáveis clínicas importantes (hipertensão, diabetes, tabagismo, nutrição),
  o que limita o desempenho.
- Dados de um único ano e município. A equidade entre grupos (raça/cor, escolaridade, idade)
  ainda precisa ser avaliada.

Discussão completa no notebook 07.
