---
title: RaDaR: um modelo de raciocínio para doenças raras e o que o ensaio com médicos mostra
summary: Um modelo aberto de 32 bilhões de parâmetros melhorou em 21,4 pontos percentuais o acerto diagnóstico de médicos em doenças raras, em comparação com a busca na internet. A comparação é com a busca, não com o atendimento habitual.
date: 2026-12-12
translation: false
draft: true
---
**O que foi feito.** Chen e colaboradores desenvolveram o RaDaR (Rare Disease Navigator), um
modelo de linguagem aberto, com 32 bilhões de parâmetros, voltado ao diagnóstico de doenças
raras. Ele foi treinado com 49.170 casos descritos em texto livre, de fontes públicas, e
104.666 casos sintéticos. A avaliação teve três partes: testes em bases públicas e em quatro
conjuntos de validação externos, um estudo de coorte retrospectivo e um ensaio randomizado em
que médicos receberam ou não a ajuda do modelo.

**O que foi encontrado.** Entre os modelos abertos avaliados, o RaDaR teve o melhor
desempenho, inclusive acima do DeepSeek-R1, de 671 bilhões de parâmetros. Na coorte
retrospectiva, ele colocou o diagnóstico final entre as cinco primeiras sugestões, antes de
o diagnóstico ser suspeitado e registrado pela equipe, em 61,1% dos casos. O intervalo médio
entre a primeira sugestão certa do modelo e a primeira suspeita documentada foi de 1,9 mês,
cerca de 50,2% do tempo entre a primeira consulta e a suspeita no centro participante. No
ensaio randomizado, a ajuda do RaDaR melhorou a acurácia diagnóstica dos médicos, o desfecho
primário, em 21,4 pontos percentuais em comparação com a busca na internet sozinha
(P < 0,0001).

**O que o estudo não mostra.** O comparador do ensaio é a busca na internet, não o
atendimento habitual nem a opinião de um especialista em doenças raras. O desfecho é o acerto
diagnóstico no ensaio, não o tempo até o diagnóstico nem a evolução do paciente. O número de
meses vem de um único centro e de uma análise retrospectiva, em que o modelo é aplicado depois
de o caso ter terminado. O resumo também não esclarece quantos médicos e casos entraram no
ensaio, então o tamanho da amostra precisa ser conferido no texto completo.

**A pergunta que fica.** Quando uma IA sugere um diagnóstico raro em que você não tinha
pensado, o que você faz antes de agir?

**Referência.** Chen et al. A reasoning large language model for rare-disease diagnosis: a
randomized AI physician-assistance trial. *Nature Medicine* 2026;32.
doi:10.1038/s41591-026-04765-0. Registro: Chinese Clinical Trial Registry ChiCTR2500115619.
