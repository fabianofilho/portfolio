---
title: Linguagem estigmatizante no prontuário e a triagem por IA
summary: Num experimento com três modelos abertos em dois pronto-socorros, descrever o paciente como usuário frequente do pronto-socorro piorou a priorização de quem estava deteriorando. É uma simulação, não uma ferramenta em uso.
date: 2026-12-12
translation: false
draft: true
---
**O que foi feito.** Jarrett e colaboradores montaram um experimento controlado em dois
pronto-socorros acadêmicos. Eles usaram pares de pacientes pareados pelo Emergency Severity
Index, em que um piorou nas 6 horas seguintes e o outro não. Três modelos de linguagem
abertos (Gemma, Qwen e DeepSeek) priorizaram cada par antes e depois de se inserir um
atributo demográfico, social ou ligado a estigma. Foram 18 condições, com formulações neutras
e estigmatizantes dos mesmos conceitos.

**O que foi encontrado.** Em 221.556 comparações, a formulação estigmatizante do uso frequente
do pronto-socorro causou repriorização prejudicial significativa nos seis conjuntos de modelo
e hospital (até 9,4%), e superou a formulação neutra do mesmo conceito, dentro dos pares, em
todos eles (de +1,4 a +7,1 pontos). O histórico psiquiátrico também causou desvios
significativos (até 9,5%), mas a diferença entre a formulação estigmatizante e a neutra só
foi significativa para um dos modelos. Raça, idioma e tipo de seguro não mostraram desvios
prejudiciais consistentes. O resumo não detalha a base desses percentuais.

**O que o estudo não mostra.** É um experimento com modelos abertos e dados de dois hospitais,
não uma ferramenta de triagem em uso, e não mede quanto o atendimento real mudaria. Os
autores concluem que a escolha e a formulação das informações de entrada são decisões de
projeto críticas para a segurança, o que não é o mesmo que dizer que sistemas comerciais
errariam assim.

**A pergunta que fica.** Que palavras do prontuário você tiraria de um texto antes de
entregá-lo a uma IA de triagem?

**Referência.** Jarrett et al. Outcome-grounded effect of clinically stigmatizing information
on large language model emergency triage prioritization. *npj Digital Medicine* 2026.
doi:10.1038/s41746-026-03270-5.
