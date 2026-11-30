# Monitoramento e Diagnóstico Estatístico - Aquário Municipal de SP

Neste repositório está contido um notebook Python e suas análises são resultados de uma atividade prática desenvolvida a partir do repositório base **[case-aquario-dados](https://github.com/ChiaviniK/case-aquario-dados)**, que simula uma **intranet operacional** do Aquário Municipal de São Paulo, disponível em:
🔗 [AquaSys 2.0](https://chiavinik.github.io/case-aquario-dados/intranet.html)

### 🖥️ Interface do Sistema (AquaSys 2.0)
Para contextualização do ambiente operacional simulado, a tela inicial da intranet corporativa utilizada como base para este projeto está ilustrada abaixo:

![Interface AquaSys 2.0](Aquasys2_tela_inicial.png)

---

## 📋 Objetivo do Projeto
O objetivo principal deste projeto é cruzar dados operacionais de visitação e faturamento com os parâmetros físico-químicos dos tanques de espécies marinhas e fluviais extraídos do sistema integrado para identificar inconformidades biológicas e entender o impacto do público na fauna.

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas** (manipulação de dados e engenharia de features)
- **NumPy** (lógica matemática vetorial)
- **Plotly** (gráficos interativos e dinâmicos)
- **Seaborn & Matplotlib** (visualização de matrizes estatísticas)

## 📓 Notebook de Análise (Google Colab)

Todo o código-fonte, tratamento dos dados, cálculos estatísticos e visualizações interativas podem ser acessados e executados diretamente no notebook do projeto:

- 🔗 **[Abrir Notebook no Google Colab](Desafio_Aquario_SP.ipynb)**
- **Conteúdo do Notebook:** Extração e limpeza das bases operacionais, verificação de limites biológicos por recinto, matrizes de correlação, regressões lineares e geração dos gráficos analíticos.

## 🚀 O que foi desenvolvido neste Notebook

1. **Engenharia e Preparação de Dados:**
  - Importação automatizada de dados operacionais e de visitação via fontes remotas do ecossistema da intranet simulada.
  - Desmembramento de parâmetros biológicos armazenados em formato semiestruturado (colunas de dicionários/JSON de faixas de segurança de Temperatura, Oxigênio Dissolvido e pH) em colunas numéricas de mínimo e máximo usando `.apply(pd.Series)`.

2. **Análise de Correlação e Impacto:**
  - **Qualidade de Água:** Cálculo da correlação entre Temperatura e Oxigênio Dissolvido (r = -0.93 no tanque de Tubarões), evidenciando a física de dissolução de gases em águas aquecidas.
  - **Impacto de Visitantes:** Correlação de quase `+0.99` entre a quantidade de visitantes e ruído acústico gerado nos recintos, além do impacto direto no faturamento (r = +0.9958).

3. **Diagnóstico e Conformidade Biológica (Auditoria):**
  - Avaliação automatizada linha a linha de registros fora dos limites seguros de sobrevivência por recinto.
  - Identificação de ocorrências críticas de desvios em oxigênio dissolvido e picos de amônia (com destaque crítico para o tanque `TQ-02-RECIFE`).

4. **Visualizações Gráficas:**
  - Gráficos de dispersão interativos com retas de regressão (OLS) pelo Plotly.
  - Gráficos de eixos duplos (Barra + Linha) relacionando média de público e poluição sonora em decibéis por dia útil e feriados.
  - Boxplots interativos customizados com Plotly exibindo faixas de distribuição de Oxigênio Dissolvido por tanque e linhas de limite de segurança (`shapes` dinâmicos com anotações de valores).

---

## 📄 Relatório Executivo da Auditoria

Os resultados consolidados da auditoria operacional e estatística estão reunidos no documento **[Relatorio_Executivo_Auditoria.md](Relatorio_Executivo_Auditoria.md)**, estruturado para apoiar decisões técnicas e gerenciais:

- **Sumário Executivo:** Síntese dos principais achados de qualidade da água, impacto da visitação e direcionamentos prioritários.
- **Diagnóstico Numérico:** Estatística descritiva, faixas seguras do cadastro técnico, matrizes de correlação e covariância.
- **Painel Visual:** Gráficos e análises associadas sobre relações físico-químicas, fluxo de visitantes (segregando dias sem feriado e feriados isolados) e distribuição de oxigênio dissolvido por recinto.
- **Respostas Técnicas e Plano de Ação:** Respostas às questões do caso, recomendações à diretoria, cronograma de implementação e indicadores de acompanhamento.

---
*DISCLAIMER: A formatação dos gráficos foi auxiliada por ferramentas de IA dentro do ambiente do colab*
