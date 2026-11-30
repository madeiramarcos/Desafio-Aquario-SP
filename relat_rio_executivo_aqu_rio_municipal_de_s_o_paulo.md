# AQUÁRIO MUNICIPAL DE SÃO PAULO
**Divisão de Biomonitoramento e Inteligência de Dados**

## RELATÓRIO TÉCNICO — AUDITORIA OPERACIONAL
### Relatório Executivo: Diagnóstico de Qualidade da Água e Bem-Estar Animal
*Auditoria físico-química e acústica dos recintos através de Python e estatística*

| Identificação | Informação |
| :--- | :--- |
| **Equipe de analistas** | Alvaro, Diogo, Leandro S1, Marcus M1, Pablo H, Lucilene, Silvana T, Lucas A2 |
| **Módulo / disciplina** | Ciência de Dados com Python, Pandas e Estatística Aplicada |
| **Orientador / docente** | Prof. Luyz Chiavini (conforme modelo) |
| **Data de entrega** | 27/11/2026 \| Versão 1.0 |

---

### OBJETIVO DA AUDITORIA
Identificar riscos à qualidade da água e ao bem-estar animal e propor intervenções que conciliem segurança biológica e sustentabilidade financeira.

---

## 1. Sumário Executivo

A análise de 1.440 registros de qualidade da água, distribuídos em 180 dias e quatro recintos, identificou desvios de oxigenação em todos os tanques e desvios de temperatura em três. A deficiência de oxigênio é a prioridade de intervenção: 196 medições (13,61%) ficaram abaixo dos mínimos individuais. A temperatura apresentou associação negativa com o oxigênio ($r = -0,79$ no conjunto e $-0,93$ nos tubarões).

A visitação está fortemente associada ao ruído e à receita. O ruído também se relaciona com o estresse animal, tornando estratégica a redistribuição de público, sobretudo aos finais de semana. Recomenda-se atuar em controle térmico, controle acústico e oxigenação automatizada, sem atribuir causas a equipamentos sem inspeção.

| Evidência | Resultado | Direcionamento |
| :--- | :--- | :--- |
| **Oxigenação inadequada** | $4/4$ recintos; 196/1.440 | Intervenção ambiental prioritária |
| **Temperatura fora da faixa** | $3/4$ recintos¹ | Revisar termorregulação |
| **Visitantes $\times$ ruído / receita** | $+0,9897$ / $+0,9958$ | Gerir concentração do público |
| **Ruído $\times$ estresse** | $+0,59$ | Atenuar exposição acústica |

¹ *Classificação térmica dos recintos conforme anotações, com validação dos tubarões no gráfico.*

---

## 2. Diagnóstico Numérico

A investigação utiliza quatro bases: qualidade da água, visitação diária, cadastro técnico dos recintos e ocorrências veterinárias. Foram aplicadas estatística descritiva, correlação de Pearson, covariância e visualizações em Python (Pandas, NumPy, Seaborn, Matplotlib e Plotly).

### 2.1. Estatística descritiva — qualidade da água

| Variável | Média | Desvio padrão | Mínimo | Máximo |
| :--- | :---: | :---: | :---: | :---: |
| **Temperatura (°C)** | 24,00 | 4,44 | 15,57 | 29,32 |
| **Oxigênio ($\text{mg/L}$)** | 6,79 | 0,83 | 4,51 | 8,82 |
| **pH** | 7,74 | 0,69 | 6,43 | 8,38 |
| **Salinidade (ppt)** | 24,78 | 14,37 | 0,10 | 35,40 |
| **Amônia ($\text{mg/L}$)** | 0,044 | 0,020 | 0,005 | 0,115 |
| **Turbidez (NTU)** | 1,95 | 0,65 | 0,61 | 4,12 |

*1.440 medições; 360 por recinto, dois turnos e 180 dias. Fonte: `df_qualidade.describe()` no Colab.*

As médias gerais combinam biomas distintos e não devem ser utilizadas como limites universais. A concentração mínima de oxigênio de $4,51\text{ mg/L}$ reforça a necessidade de avaliar as medições por recinto.

### 2.2. Faixas seguras — cadastro técnico

| Recinto | Temperatura (°C) | Oxigênio ($\text{mg/L}$) | pH |
| :--- | :---: | :---: | :---: |
| **Tubarão** | 23,0 – 25,5 | 6,0 – 8,5 | 8,0 – 8,4 |
| **Recife** | 24,5 – 26,5 | 6,5 – 8,5 | 8,1 – 8,5 |
| **Pinguim** | 14,0 – 18,0 | 7,0 – 9,5 | 7,8 – 8,2 |
| **Amazônia** | 26,0 – 29,0 | 5,5 – 7,5 | 6,2 – 7,0 |

### 2.3. Correlações de Pearson

| Variáveis | $r$ | Interpretação |
| :--- | :---: | :--- |
| **Temperatura $\times$ oxigênio (geral / tubarões)** | $-0,79$ / $-0,93$ | Negativa forte / muito forte |
| **Visitantes $\times$ ruído** | $+0,9897$ | Positiva muito forte |
| **Visitantes $\times$ receita** | $+0,9958$ | Positiva quase perfeita |
| **Ruído $\times$ estresse** | $+0,59$ | Positiva moderada |
| **Oxigênio $\times$ estresse** | $-0,68$ | Negativa; maior magnitude entre os três fatores veterinários |
| **Temperatura $\times$ estresse** | $+0,47$ | Positiva moderada |

> **COVARIÂNCIA E CORRELAÇÃO**  
> A covariância visitantes $\times$ receita é de aproximadamente 199,43 milhões ($\text{pessoas} \times \text{R\$}$). A correlação normaliza esse valor pelos desvios padrão, tornando-o comparável. Associações não demonstram causalidade isoladamente.

---

## 3. Painel Visual

### Figura 1 — Matriz de correlação: tanque dos tubarões

![Matriz de Correlação - Tanque: TQ-01-TUBARAO](E:\Documents\GenerationBrazil\Canvas\Desafio - Aquario Municipal SP\figura_1_matriz_correlacao.png)

*Fonte: gráfico original renderizado no notebook (Seaborn).*

A matriz evidencia uma forte associação inversa entre temperatura e oxigênio ($-0,93$). Também há relações entre temperatura e amônia ($+0,80$), oxigênio e amônia ($-0,73$) e amônia e turbidez ($+0,73$). Esses resultados justificam o monitoramento integrado dos parâmetros e a investigação das condições de qualidade da água.

---

### Figura 2 — Temperatura $\times$ oxigênio: tanque dos tubarões

![Temperatura x Oxigênio: tanque dos tubarões](E:\Documents\GenerationBrazil\Canvas\Desafio - Aquario Municipal SP\figura_2_temperatura_oxigenio.png)

*Fonte: dados e linha de regressão OLS do gráfico Plotly armazenado no notebook.*

A tendência negativa acompanha 56 medições abaixo de $6,0\text{ mg/L}$ (15,56%). A temperatura variou de $23,86$ a $27,40\text{ }^\circ\text{C}$, com 59 medições acima de $25,5\text{ }^\circ\text{C}$ e nenhuma abaixo de $23\text{ }^\circ\text{C}$. A concentração mínima de oxigênio foi de $4,51\text{ mg/L}$. A associação indica risco de hipóxia, mas não comprova falha do sistema de refrigeração.

---

### Figura 3 — Impacto de visitantes no ruído por dia (excluindo feriados) vs. feriados isolados

![Impacto de Visitantes no Ruído por Dia (Excluindo Feriados) vs. Feriados Isolados](E:\Documents\GenerationBrazil\Canvas\Desafio - Aquario Municipal SP\figura_3_ruido_dia_barra_linha)

*Fonte: gráfico refinado do notebook segregando dias sem feriado e feriados isolados.*

A segregação entre dias sem feriado e feriados isolados evidencia que os picos de movimentação e pressão sonora não se restringem apenas aos finais de semana. Nos dias úteis sem feriado (segunda a sexta-feira), a média diária de visitantes permanece baixa e estável (abaixo de ~1.100 visitantes), com nível de ruído médio contido (em torno de ~48–50 dB). Aos sábados e domingos sem feriado, o fluxo sobe expressivamente (acima de ~4.100 visitantes), acompanhado por elevação do ruído médio para a faixa de ~73–75 dB. Já nos **feriados isolados**, observa-se o maior patamar de visitação do recorte (próximo de ~4.800 visitantes) e o pico de ruído médio (cerca de ~80 dB), reforçando a necessidade de dimensionar o controle de fluxo e a mitigação acústica também para datas de feriado, além dos finais de semana.

---

### Figura 4 — Distribuição de oxigênio dissolvido por recinto

![Distribuição de oxigênio dissolvido por recinto](E:\Documents\GenerationBrazil\Canvas\Desafio - Aquario Municipal SP\figura_4_boxplot_oxigenio.png)

*Fonte: valores do boxplot original. Linhas tracejadas indicam os mínimos individuais do cadastro técnico.*

O boxplot permite comparar as distribuições entre ambientes, respeitando os limites biológicos próprios de cada tanque. Recife apresenta a maior frequência de medições abaixo do mínimo (21,67%), seguido por Tubarão (15,56%), Amazônia (13,33%) e Pinguim (3,89%). Recomenda-se priorizar Recife e Tubarão, sem excluir os demais.

*Nota: uma medição abaixo do limite biológico não é necessariamente um outlier estatístico.*

---

## 4. Respostas Técnicas às Cinco Questões do Caso

### 4.1. Qual o coeficiente entre temperatura e oxigênio dissolvido? Por que isso ocorre fisicamente?
O coeficiente de Pearson é $-0,79$ no conjunto dos quatro recintos e $-0,93$ no tanque dos tubarões. O aumento da temperatura reduz a solubilidade do oxigênio na água em equilíbrio. Temperaturas mais altas também podem elevar a demanda metabólica de espécies aquáticas, agravando o risco de hipóxia. Os dois coeficientes correspondem a escopos distintos da análise.

### 4.2. Existe correlação entre visitantes e ruído? Como o ruído se relaciona com o estresse?
Sim. Visitantes e ruído apresentam $r = +0,9897$; ruído e índice de estresse, $r = +0,59$ nos 208 registros veterinários. Estímulos sonoros e vibrações podem alterar o comportamento e a alimentação dos animais. Os resultados sustentam medidas de controle acústico, sem comprovar que o ruído seja a única causa do estresse.

### 4.3. Por que a covariância é de ~199 milhões e a correlação é próxima de 0,99?
A covariância de aproximadamente 199,43 milhões depende das unidades ($\text{pessoas} \times \text{reais}$). Pearson divide a covariância pelo produto dos desvios padrão, padronizando o resultado entre $-1$ e $+1$. O valor observado, $+0,9958$, indica associação linear positiva quase perfeita: visitação e receita tendem a crescer juntas.

### 4.4. Quais tanques ultrapassaram os limites seguros?

| Recinto | Temperatura | $O_2$ mínimo observado | Abaixo do mínimo $O_2$ |
| :--- | :---: | :---: | :---: |
| **TQ-01-TUBARAO** | Acima do máximo | $4,51\text{ mg/L}$ | $56/360$ (15,56%) |
| **TQ-02-RECIFE** | Acima do máximo | $4,87\text{ mg/L}$ | $78/360$ (21,67%) |
| **TQ-03-PINGUIM** | Adequada | $6,54\text{ mg/L}$ | $14/360$ (3,89%) |
| **TQ-04-AMAZONIA** | Acima do máximo | $4,52\text{ mg/L}$ | $48/360$ (13,33%) |
| **Total** | **$3/4$ recintos** | — | **196/1.440 (13,61%)** |

Todos os recintos apresentaram oxigenação abaixo dos limites. O pH permaneceu dentro das faixas segundo as anotações iniciais. A oxigenação foi validada a partir dos dados armazenados nos gráficos; a conformidade do pH e a temperatura dos demais recintos não puderam ser recalculadas individualmente com as saídas salvas.

### 4.5. Quais são as três recomendações práticas à diretoria?
1. Otimizar a termorregulação e a manutenção preventiva.
2. Distribuir o fluxo de visitantes e atenuar o ruído.
3. Automatizar o monitoramento e a aeração preventiva, respeitando os limites específicos de cada recinto.

A seção seguinte detalha a execução e os indicadores.

---

## 5. Plano de Ação Recomendado à Diretoria Geral

O plano prioriza segurança biológica, bem-estar animal e sustentabilidade financeira. Os responsáveis, prazos e metas são propostas para validação pela diretoria e pelas equipes técnicas.

| Medida | O que fazer | Responsáveis | Impacto esperado |
| :--- | :--- | :--- | :--- |
| **1. Controle térmico** | Inspecionar chillers e circulação; revisar capacidade e redundância; manter equipamentos e configurar alertas por recinto. | Manutenção, Engenharia e Laboratório | Maior estabilidade térmica e menor risco de hipóxia. |
| **2. Gestão de visitação e ruído** | Agendar por horários, limitar ocupação simultânea, incentivar dias úteis, sinalizar e avaliar isolamento acústico. | Operações, Comercial, Monitoria e Veterinária | Menor exposição a ruído, preservando a receita. |
| **3. Oxigenação automatizada** | Instalar sensores calibrados, alarmes e aeração preventiva com contingência; centralizar telemetria e protocolos de resposta. | Biologia, Laboratório, Manutenção e Tecnologia | Menos desvios de oxigênio e resposta mais rápida. |

### 5.1. Cronograma proposto

| Prazo | Entregável |
| :--- | :--- |
| **Imediato / 0–7 dias** | Corrigir desvios ativos e inspecionar aeração e refrigeração. |
| **7–30 dias** | Manutenção térmica e piloto de gestão de fluxo de visitantes. |
| **30–60 dias** | Medidas acústicas, sensores e aeração automatizada. |
| **60–90 dias** | Dashboard integrado, avaliação do piloto e revisão dos indicadores. |

### 5.2. Indicadores de acompanhamento

| Indicador | Meta ou critério |
| :--- | :--- |
| **Medições de $O_2$ e temperatura dentro da faixa** | 100% como objetivo de segurança, por recinto. |
| **Ruído de fim de semana e estresse animal** | Reduzir em relação à linha de base; validar limites acústicos. |
| **Tempo de resposta e ocorrências veterinárias** | Reduzir; definir metas após medição inicial. |
| **Receita mensal e receita média por visitante** | Preservar ou aumentar, respeitando os limites biológicos. |

---

## 6. Conclusão Executiva

A oxigenação inadequada é a prioridade operacional, acompanhada da necessidade de estabilidade térmica e gestão da exposição ao ruído. A implementação coordenada das três medidas permite evoluir para uma gestão preventiva, orientada por dados. A diretoria deve acompanhar resultados e ajustar as intervenções sem comprometer a segurança dos animais.

---

*Fontes: notebook `desafio_aquario.ipynb`, código Python, cadastro técnico e anotações do estudo. Limitações: análise observacional; sem confirmação de falha de equipamento, duração dos desvios ou turnos críticos. Os gráficos 2–4 foram reconstituídos com os dados salvos no notebook; o boxplot utiliza mínimos individuais.*