---
title: MedLog: um registro de eventos para saber como a IA é usada na medicina
summary: Um artigo na Nature propõe um protocolo de registro de cada interação de um modelo de IA com uma pessoa ou fluxo, inspirado no syslog da computação, e o aplica em quatro implantações nos EUA, na Suíça e no Vietnã. É uma proposta com aplicações descritivas, não uma prova de que o registro melhora desfechos.
date: 2026-12-26
translation: false
draft: false
---
**O que foi feito.** Noori e colaboradores propõem o MedLog, um protocolo de registro em nível de evento para IA médica. A analogia é o syslog, que registra eventos em sistemas de computação: cada vez que um modelo interage com uma pessoa, outro algoritmo ou um fluxo automatizado, cria-se um registro. Cada registro tem nove campos: header, model, user, target, inputs, artifacts, outputs, outcomes e feedback. O protocolo foi aplicado em quatro implantações nos EUA, na Suíça e no Vietnã: previsão de piora na UTI, monitoramento da progressão de tétano por sinais de dispositivos vestíveis, relatório automatizado de qualidade em sepse e previsão de comparecimento de pacientes.

**O que foi encontrado.** Os registros capturaram o comportamento do modelo, as interações no fluxo de trabalho e os desfechos seguintes. Entre os exemplos, uma queda de desempenho do modelo de comparecimento durante eventos climáticos severos e mais exames laboratoriais depois de alertas de piora na UTI. Amostragem por risco e retenção por ciclo de vida limitam o volume de dados, e um cache de escrita diferida permite o uso onde a rede é intermitente. O protocolo também aceita registros detalhados de fluxos com agentes e várias etapas.

**O que o estudo não mostra.** Pelo resumo, o trabalho descreve o protocolo e o aplica em quatro usos. Ele não demonstra que manter esses registros reduz eventos adversos nem melhora desfechos de pacientes, e não mede o custo de operar o registro numa instituição.

**A pergunta que fica.** Na sua instituição, quem teria acesso a esse tipo de registro quando uma IA erra?

**Referência.** Noori et al. A universal log for medical AI. *Nature* 2026. doi:10.1038/s41586-026-11510-7.
