---
title: O teto das variáveis
summary: Sete modelos de diabetes, de uma regressão logística a um ensemble ajustado, chegaram todos à mesma AUC. O que esse empate diz sobre os dados, e por que o próximo mês de trabalho pertence às variáveis.
date: 2026-04-01
translation: true
draft: false
---
Construímos um modelo para prever diabetes tipo 2 numa grande operadora de saúde que tem
hospitais, prontos-socorros e laboratórios próprios, com um identificador único do paciente
ligando os registros de atenção primária, emergência, hospital e laboratório. Cada janela
de paciente trazia doze meses de história antes da data índice e 38 variáveis: treze exames
laboratoriais, seis marcadores de comorbidade, a frequência com que a pessoa usava a rede e
os sinais vitais. Pressão arterial, frequência cardíaca, peso e altura vieram do texto livre
das anotações dos médicos, que extraímos com expressões regulares.

Depois treinamos tudo. Uma regressão logística, uma random forest, histogram gradient
boosting, XGBoost e LightGBM, cada um ajustado com cinquenta rodadas de busca bayesiana, um
ensemble por votação e uma versão do melhor deles com calibração isotônica. No conjunto de
teste, os sete chegaram a uma área sob a curva de 0,760, com o mesmo intervalo de 95%, de
0,757 a 0,763. A regressão logística foi tão boa quanto o ensemble. Glicemia de jejum,
histórico de hipertensão e ureia carregavam a maior parte do sinal, que é o que qualquer
endocrinologista teria apostado.

Esse empate me fez escrever um viewpoint curto para dar nome ao padrão: feature ceiling, o
teto das variáveis. É o ponto em que a informação contida nas variáveis disponíveis define
o limite do desempenho, qualquer que seja o algoritmo. O viewpoint foi aceito pela JMIR AI
em setembro. A ideia é simples e, na minha experiência, as equipes quase nunca agem a
partir dela. Quando os modelos convergem, a reação habitual é marcar mais uma rodada de
busca de hiperparâmetros.

A maioria de nós aprendeu a construir modelos de predição como um problema de engenharia.
Escolha o algoritmo, ajuste, deixe o pipeline robusto, relate o melhor número. Tudo isso
vale a pena, e tudo isso supõe algo que ninguém confere: que as variáveis têm informação
suficiente sobre o desfecho. No nosso caso, tinham o suficiente para 0,76. Mais cinquenta
tentativas no Optuna não mudariam isso, e o empate entre sete modelos era a evidência mais
clara que teríamos.

As perguntas úteis vêm antes de treinar o primeiro modelo. Quais variáveis clinicamente
relevantes estão na base, e quais faltam porque o sistema nunca as registrou? Existe dado
faltante que acompanha o fluxo do cuidado? A maioria dos beneficiários nunca entrou na nossa
coorte, e o principal motivo foi a falta de um único exame de laboratório no ano anterior.
Quem faz o exame não é uma amostra aleatória. As variáveis descrevem o paciente numa janela
compatível com o desfecho? Doze meses de história são um olhar curto para uma doença que
leva anos para se desenvolver. Essas perguntas tomam uma tarde. Feitas no fim, explicam o
resultado decepcionante; feitas no começo, mudam o desenho.

Elas também mostram onde está o próximo ganho. O caminho para passar de 0,76 nunca seria um
modelo maior. Seria algo que o modelo não conseguia ver: a trajetória da glicemia ao longo
de vários anos, as prescrições, a alimentação e a atividade física, a história familiar,
onde a pessoa mora e quanto ganha. Parte disso provavelmente está no mesmo texto livre de
onde tiramos a pressão arterial. Parte nunca foi registrada em lugar nenhum. Esse trabalho é
mais lento e menos glamouroso do que ajustar modelos, e é o trabalho que move a curva.

O teto é definido muito antes de alguém abrir um notebook. As variáveis que um modelo pode
usar foram decididas anos antes por quem desenhou o formulário de admissão, escolheu quais
medidas ganhariam um campo próprio e decidiu quais sistemas conversariam entre si. Aquela
operadora tinha uma vantagem que falta a muitos sistemas de saúde: um identificador único
entre atenção primária, emergência, hospital e laboratório. Onde os registros de
mortalidade, internação e notificação foram construídos como sistemas separados, juntá-los
ainda exige linkage probabilístico. Um modelo treinado em qualquer um dos dois herda essas
decisões.

Vi a mesma coisa de novo em agosto, num problema de outro tipo. Três modelos de previsão de
óbitos cardiovasculares mensais, a partir de um registro público de mortalidade, terminaram
a no máximo 0,13 ponto percentual um do outro, e nove anos a mais de história reduziram o
erro de 1,2 a 1,7 ponto. Mais dados venceram qualquer escolha de modelo.

Isso importa mais agora que os agentes fazem a maior parte da modelagem. Um agente consegue
testar quarenta famílias de modelos numa noite e relatar o vencedor numa tabela limpa. Vai
bater no teto mais rápido do que nós batemos, e não consegue levantá-lo. Não consegue
acrescentar um campo que o sistema nunca registrou, nem perguntar ao médico por que o peso
vai para a anotação e não para um campo do formulário. O empate entre modelos levava meses
para uma equipe descobrir. Agora leva uma noite, e o que a equipe faz na manhã seguinte
continua sendo decisão nossa.

Por isso trato o teto das variáveis como um diagnóstico, feito de propósito, com uma lista
curta de checagens na fase de desenho e um plano para o que fazer quando os modelos
convergirem. A convergência é informação sobre os dados. Leia cedo, e gaste o próximo mês
nas variáveis.

*O viewpoint: [The Feature Ceiling: Recognizing Data-Driven Performance Limits as a Diagnostic Category in Clinical Machine Learning](https://doi.org/10.2196/preprints.96900), JMIR AI, 2026 (no prelo).*
