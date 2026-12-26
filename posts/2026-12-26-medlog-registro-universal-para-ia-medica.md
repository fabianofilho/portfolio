---
title: MedLog: an event log to know how AI is used in medicine
summary: A paper in Nature proposes a protocol to record each interaction of an AI model with a person or workflow, inspired by syslog in computing, and applies it in four deployments in the US, Switzerland and Vietnam. It is a proposal with descriptive applications, not proof that logging improves outcomes.
date: 2026-12-26
translation: true
draft: false
---
**What was done.** Noori and colleagues propose MedLog, a protocol for event-level logging of medical AI. The analogy is syslog, which records events in computer systems: each time a model interacts with a person, another algorithm or an automated workflow, a record is created. Each record has nine fields: header, model, user, target, inputs, artifacts, outputs, outcomes and feedback. The protocol was applied in four deployments in the US, Switzerland and Vietnam: prediction of deterioration in the ICU, monitoring of tetanus progression from wearable signals, automated sepsis quality reporting and prediction of patient attendance.

**What was found.** The records captured model behavior, interactions in the workflow and the outcomes that followed. Examples include a drop in the performance of the attendance model during severe weather and more laboratory testing after ICU deterioration alerts. Risk-based sampling and lifecycle-aware retention limit the volume of data, and write-behind caching allows use where the network is intermittent. The protocol also accepts detailed records of agentic and multi-stage workflows.

**What the study does not show.** According to the abstract, the paper describes the protocol and applies it in four uses. It does not show that keeping these records reduces adverse events or improves patient outcomes, and it does not measure the cost of running the log in an institution.

**The question that remains.** In your institution, who would have access to this kind of record when an AI makes a mistake?

**Reference.** Noori et al. A universal log for medical AI. *Nature* 2026. doi:10.1038/s41586-026-11510-7.
