Below is a **formal, publishable white paper draft** based on Option C, with a **title page, abstract, key claims box, structured sections, figure placements, and a formatted reference list** suitable for distribution.

---

# **Reliable Self-Improvement for AI Agents**  
## *From Reflection Loops to Eval-Gated Production Systems*

**White Paper**  
**Date:** 25 April 2026  
**Version:** Draft for distribution  
**Prepared by:** *[Author / Organization Name]*

---

## Title Page

# **Reliable Self-Improvement for AI Agents**  
## *From Reflection Loops to Eval-Gated Production Systems*

### White Paper

**Prepared for:** *[Audience / Client / Internal Leadership Team]*  
**Prepared by:** *[Author / Organization]*  
**Date:** 25 April 2026  
**Version:** 1.0 Draft

### Suggested citation
*Author / Organization.* (2026). **Reliable Self-Improvement for AI Agents: From Reflection Loops to Eval-Gated Production Systems**.

---

## Abstract

AI agents are moving from static task executors toward adaptive systems that can improve over time. Yet reliable self-improvement does not arise from unconstrained autonomy. It emerges from a systems architecture that couples execution, memory, evaluation, optimization, and controlled deployment. This white paper argues that self-improving agents should be understood as closed-loop systems that transform execution traces and outcomes into better future behavior while remaining observable, auditable, and governable. Drawing on foundational work in iterative self-feedback and reflective memory, as well as recent 2026 research on lifecycle-based self-improvement, memory distillation, scalable prompt learning, multi-agent optimization, and embodied agent governance, this paper proposes a reference architecture for reliable self-improving agents in both digital and physical settings. The central conclusion is that the next competitive advantage in agent systems will come not from raw autonomy alone, but from **compounding adaptation under evaluation and control**. [Source](https://arxiv.org/abs/2303.17651) [Source](https://arxiv.org/abs/2303.11366) [Source](https://arxiv.org/abs/2603.25681) [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## Key Claims

> ### **Key Claims Box**
> 1. **Self-improving agents are systems, not just models.** Their capabilities emerge from the interaction of runtime execution, memory, optimization, evaluation, and governance. [Source](https://arxiv.org/abs/2603.25681)  
> 2. **Reflection alone is not enough.** The strongest architectures use a full closed-loop lifecycle spanning data acquisition, data selection, refinement, and evaluation. [Source](https://arxiv.org/abs/2603.25681)  
> 3. **The highest-value memory is distilled guidance, not raw history.** Recent work shows gains from extracting heuristics, recovery patterns, and optimization tips from experience. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600)  
> 4. **Evaluation is the control layer for self-improvement.** Without explicit evals, self-improving systems become self-modifying systems with limited reliability. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)  
> 5. **For Physical AI, self-improvement must be grounded in executability, world models, and runtime governance.** Visual plausibility or simulated reward is not sufficient. [Source](https://arxiv.org/abs/2602.11075) [Source](https://arxiv.org/abs/2604.07833) [Source](https://arxiv.org/abs/2604.19092)

---

## Contents

1. Executive Summary  
2. Introduction  
3. Defining Reliable Self-Improvement  
4. Recent Literature and What It Changes  
5. Reference Architecture  
6. Memory Distillation and Transferable Heuristics  
7. Optimizer Control Planes and System Evolution  
8. Evaluation as the Control Layer  
9. Self-Improving Agents for Physical AI  
10. Deployment Roadmap  
11. Strategic Implications  
12. Conclusion  
13. References

---

## 1. Executive Summary

Most production AI agents today remain fundamentally static. They may plan, use tools, and execute multi-step tasks, but they usually do so with fixed prompts, fixed workflows, and limited capacity to learn systematically from prior failures. This creates a structural mismatch with real operating environments, where interfaces change, user intent evolves, tools degrade, and failure modes accumulate over time. [Source](https://www.anthropic.com/research/building-effective-agents) [Source](https://arxiv.org/abs/2308.11432)

Reliable self-improvement addresses this mismatch by treating adaptation as a first-class systems capability. In this view, an agent is only one part of a broader loop that captures traces, evaluates outcomes, distills learnings, proposes changes, and promotes only those changes that pass quality, safety, cost, and reliability thresholds. The most important shift is conceptual: self-improvement should be framed not as unconstrained self-modification, but as **eval-gated, evidence-based system evolution**. [Source](https://arxiv.org/abs/2603.25681) [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

The newest literature strengthens this architecture. Recent work suggests the field is moving beyond single-run reflection toward lifecycle-based systems, distilled memory, scalable prompt learning, multi-agent self-optimization, and embodied runtime governance. As agents expand into robotics and other physical settings, this discipline becomes even more important. In those domains, self-improvement must be constrained by world models, executability, and external control boundaries. [Source](https://arxiv.org/abs/2603.25681) [Source](https://arxiv.org/abs/2604.04247) [Source](https://arxiv.org/abs/2604.20714) [Source](https://arxiv.org/abs/2602.11075)

---

## 2. Introduction

The first generation of agent systems demonstrated that large models can do more than answer questions. They can plan, search, use tools, navigate software, and complete long-horizon tasks. Yet production brittleness remains common. Agents often perform well in narrow demos and controlled workflows but degrade when confronted with evolving environments, ambiguous tasks, noisy tools, or shifting interfaces. The issue is not only model quality. It is the lack of a robust mechanism for turning operational failures into validated future improvements. [Source](https://arxiv.org/abs/2308.11432) [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

As organizations push agents into revenue-bearing and safety-relevant workflows, reactive maintenance no longer scales. Teams frequently rely on manual debugging, prompt edits, and case-by-case patching without a dependable way to detect regressions or verify that a proposed improvement actually improves the system. This operational model is fragile, especially for multi-tool or multi-agent systems where behavior emerges from interactions across prompts, tools, handoffs, and memory. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)

For this reason, the next stage of agent development requires a new architectural principle: **the agent runtime must be embedded in a governed improvement loop**. Reliable self-improvement is therefore best understood not as a single algorithm, but as a design discipline that joins runtime execution, learning, evaluation, and deployment control into one coherent system. [Source](https://www.anthropic.com/research/building-effective-agents) [Source](https://arxiv.org/abs/2603.25681)

---

## 3. Defining Reliable Self-Improvement

Self-improvement in AI agents can occur at multiple levels. At the first level, **test-time improvement** helps an agent revise its answer or strategy within a single run. At the second level, **system-level improvement** changes prompts, routing logic, memory usage, tool policies, or orchestration workflows using evidence from many runs. At the third level, **model-level improvement** generates or selects data that later improves underlying model weights or task policies. These levels should be distinguished because they differ in scope, cost, and risk. [Source](https://arxiv.org/abs/2303.17651) [Source](https://arxiv.org/abs/2303.11366) [Source](https://arxiv.org/abs/2405.20309)

Foundational work established that meaningful gains can occur without retraining. Self-Refine showed that a model can critique and iteratively improve its own outputs. Reflexion showed that verbal reinforcement and episodic memory can improve future decisions without direct parameter updates. More recent work extends these principles across full system architectures, including self-improving coding agents and web agents improved through self-generated data. [Source](https://arxiv.org/abs/2303.17651) [Source](https://arxiv.org/abs/2303.11366) [Source](https://arxiv.org/abs/2504.15228) [Source](https://arxiv.org/abs/2405.20309)

A practical definition follows: **a reliable self-improving agent is an agentic system that converts execution outcomes into validated future improvements across outputs, policies, memory, workflows, or models while remaining bounded by explicit evaluation and governance constraints**. [Source](https://arxiv.org/abs/2603.25681) [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 4. Recent Literature and What It Changes

The newest literature suggests three important shifts in the field. First, reflection is no longer the whole story. Recent synthesis work frames self-improvement as a **closed-loop lifecycle** involving data acquisition, data selection, model optimization, inference refinement, and autonomous evaluation. This pushes the conversation beyond recursive prompting toward a fuller systems view. [Source](https://arxiv.org/abs/2603.25681)

Second, memory is increasingly treated as **distilled and retrievable guidance**. Experiential Reflective Learning extracts heuristics from prior trajectories and retrieves them selectively for future tasks. Trajectory-Informed Memory Generation turns traces into strategy tips, recovery tips, and optimization guidance with provenance. Similar ideas now appear in embodied systems. The strongest memory is not the longest history, but the most transferable abstraction. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600) [Source](https://arxiv.org/abs/2603.24018)

Third, the unit of optimization is expanding. Combee scales prompt learning across large trace sets and parallel agents. TPGO models a multi-agent system as an optimizable graph of agents, tools, and workflows. Group-Evolving Agents shows that agent populations can improve by sharing exploratory diversity. These developments imply that future self-improving systems may look more like governed portfolios of variants than a single self-editing runtime. [Source](https://arxiv.org/abs/2604.04247) [Source](https://arxiv.org/abs/2604.20714) [Source](https://arxiv.org/abs/2602.04837)

### Selected recent papers

| Paper | Contribution |
|---|---|
| [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) | Defines a closed-loop lifecycle for self-improvement |
| [Experiential Reflective Learning](https://arxiv.org/abs/2603.24639) | Shows heuristic extraction and selective retrieval |
| [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) | Converts traces into reusable strategy and recovery guidance |
| [Combee](https://arxiv.org/abs/2604.04247) | Scales prompt learning across many traces |
| [TPGO](https://arxiv.org/abs/2604.20714) | Optimizes full multi-agent graphs |
| [Group-Evolving Agents](https://arxiv.org/abs/2602.04837) | Uses shared experience for open-ended evolution |

---

## 5. Reference Architecture

A publishable reference architecture for reliable self-improvement is best described as a **three-plane system**: a runtime plane, a learning plane, and an optimization-and-governance plane. This structure keeps real-time task execution simple while moving complexity into controlled offline or asynchronous loops. [Source](https://www.anthropic.com/research/building-effective-agents) [Source](https://arxiv.org/abs/2603.25681)

The **runtime plane** performs live task work: planning, retrieval, tool use, execution, and response generation. The **learning plane** ingests traces and outcomes, diagnoses failures, and distills reusable guidance from experience. The **optimization-and-governance plane** proposes updates to prompts, routing, tools, workflows, memory schemas, or code, then validates those updates through replay, benchmarking, and controlled deployment. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600) [Source](https://arxiv.org/abs/2604.20714)

```text
                     ┌─────────────────────────────┐
                     │       User / Environment    │
                     └─────────────────────────────┘
                                   │
                                   ▼
                      ┌──────────────────────────┐
                      │      Runtime Plane       │
                      │ plan | retrieve | act    │
                      │ tools | respond          │
                      └──────────────────────────┘
                                   │
                          traces, outcomes, logs
                                   ▼
                      ┌──────────────────────────┐
                      │      Learning Plane      │
                      │ diagnose failures        │
                      │ distill heuristics       │
                      │ build memory artifacts   │
                      └──────────────────────────┘
                                   │
                     learnings, candidates, evidence
                                   ▼
               ┌─────────────────────────────────────────┐
               │ Optimization + Governance Plane         │
               │ prompt/routing/workflow/code updates    │
               │ replay evals | canary | rollback        │
               └─────────────────────────────────────────┘
                                   │
                                   ▼
                      ┌──────────────────────────┐
                      │   Versioned Agent Stack  │
                      │ prompts | tools | graph  │
                      │ memory | policies        │
                      └──────────────────────────┘
```

### Figure 1. Evaluator-optimizer pattern

![Evaluator-optimizer workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F14f51e6406ccb29e695da48b17017e899a6119c7-2401x1000.png&w=3840&q=75)

*Source:* [Anthropic – Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)

---

## 6. Memory Distillation and Transferable Heuristics

One of the clearest recent findings is that self-improving agents should not merely accumulate logs. They should convert experience into **portable guidance**. A long trajectory may help debugging, but it is rarely the best unit of memory for future action. Distilled heuristics, recovery rules, and optimization hints are more reusable across tasks and more practical to retrieve at inference time. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600)

ERL shows that agents can improve by extracting heuristics from prior trajectories and retrieving them based on task similarity. Trajectory-Informed Memory Generation shows that traces can be turned into typed guidance with provenance, including successful strategies, failure recoveries, and optimization lessons. In embodied settings, ELITE applies a similar principle by building an evolving strategy pool and retrieving relevant knowledge for similar tasks. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600) [Source](https://arxiv.org/abs/2603.24018)

This implies a concrete architectural recommendation: memory in self-improving agents should be **typed, curated, and provenance-aware**. The system should know what kind of lesson it stored, when it applies, and which evidence supports it. Selective retrieval becomes essential because indiscriminately injecting prior experiences can reduce performance, while relevant retrieval improves reliability. [Source](https://arxiv.org/abs/2603.24639) [Source](https://arxiv.org/abs/2603.10600)

---

## 7. Optimizer Control Planes and System Evolution

Self-improvement is no longer limited to tuning one prompt. Recent work suggests that modern agent stacks should be optimized at the level of **system components**: agents, tools, workflows, handoffs, and policies. This is why reliable self-improvement needs a control plane, not just a retry loop. [Source](https://arxiv.org/abs/2604.20714)

Combee addresses a practical bottleneck by scaling prompt learning across many traces and many agents in parallel without quality collapse. TPGO goes further by modeling the system as a textual parameter graph and using execution-derived feedback to optimize its structure. Group-Evolving Agents adds a population-based perspective, showing that shared exploration can improve long-term progress in open-ended optimization. Together, these approaches suggest that future self-improving agents will be managed as **versioned optimization programs**, not one-off prompt edits. [Source](https://arxiv.org/abs/2604.04247) [Source](https://arxiv.org/abs/2604.20714) [Source](https://arxiv.org/abs/2602.04837)

The operational consequence is straightforward: prompts, tools, workflow graphs, and policies should all be treated as **versioned assets subject to evaluation gates**. This is how self-improvement becomes publishable, auditable, and production-safe rather than anecdotal. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 8. Evaluation as the Control Layer

Evaluation is the mechanism that distinguishes reliable self-improvement from unsafe drift. Without evaluations, an agent may change, but there is no dependable basis for claiming that it improved. That is why evaluations should be treated as the control layer of the self-improving stack. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)

Practical guidance from Anthropic and OpenAI is consistent: start with small real-world task sets, write unambiguous tasks, isolate environments across runs, combine deterministic and model-based graders, inspect transcripts, and maintain the evaluation suite as a living artifact. These practices are not just operational hygiene. In self-improving systems, they prevent false progress caused by harness bugs, ambiguous tests, shared-state flakiness, or evaluator saturation. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)

The latest research supports this architecture directly. The 2026 lifecycle view places autonomous evaluation across all stages of self-improvement. Population-based systems use staged promotion logic. Embodied agent governance externalizes control and monitoring into a dedicated layer. Across these traditions, the common principle is that no candidate improvement should be promoted without sufficient evidence, stable evaluation conditions, and rollback capability. [Source](https://arxiv.org/abs/2603.25681) [Source](https://arxiv.org/abs/2602.04837) [Source](https://arxiv.org/abs/2604.07833)

### Figure 2. Multi-turn evaluation process

![Multi-turn eval process](https://www-cdn.anthropic.com/images/4zrzovbb/website/bd42e7b2f3e9bb5218142796d3ede4816588dec0-4584x2834.png)

*Source:* [Anthropic – Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 9. Self-Improving Agents for Physical AI

Physical AI changes the meaning of self-improvement. In digital environments, failed actions usually cost time, money, or user trust. In physical environments, failed actions can additionally create unsafe motion, broken contact dynamics, damaged hardware, or costly resets. For this reason, self-improvement in embodied systems must be defined not only in terms of higher task success, but in terms of **safer, more physically grounded adaptation**. [Source](https://arxiv.org/abs/2602.11075) [Source](https://arxiv.org/abs/2602.04411) [Source](https://arxiv.org/abs/2604.15395)

Recent work points to four design requirements. First, as shown by RISE, embodied agents should improve as much as possible in **imagined space** through world models and value-guided rollouts before acting in the real world. Second, systems like ELITE and EEAgent suggest that embodied agents benefit from storing **reusable strategies** rather than raw episodes, especially when those strategies are retrieved according to task intent and environmental similarity. Third, governance should be externalized. Recent runtime-governance work argues that policy checking, execution monitoring, rollback, and human override should sit outside the agent loop. Fourth, evaluation must focus on **executability**, not just realism. RoboWM-Bench shows that visually plausible predictions may still fail as embodied action sequences. [Source](https://arxiv.org/abs/2602.11075) [Source](https://arxiv.org/abs/2603.24018) [Source](https://arxiv.org/abs/2604.13533) [Source](https://arxiv.org/abs/2604.07833) [Source](https://arxiv.org/abs/2604.19092)

```text
 Sensors / State / Perception
              │
              ▼
      ┌──────────────────────┐
      │ Embodied Runtime     │
      │ plan | perceive | act│
      └──────────────────────┘
              │
              ▼
      ┌──────────────────────┐
      │ Runtime Governance   │
      │ policy check         │
      │ execution monitor    │
      │ rollback / override  │
      └──────────────────────┘
              │
              ▼
      ┌──────────────────────┐
      │ World Model /        │
      │ Imagination Engine   │
      │ rollout | value      │
      └──────────────────────┘
              │
              ▼
      ┌──────────────────────┐
      │ Strategy Pool /      │
      │ Distilled Memory     │
      │ intent-aware retrieval│
      └──────────────────────┘
              │
              ▼
      ┌──────────────────────┐
      │ Offline Eval +       │
      │ Limited Real Tests   │
      └──────────────────────┘
```

The broader lesson is that self-improving Physical AI is not just digital self-improvement applied to robots. It is a stricter architecture that requires world models, physically grounded memory, runtime policy enforcement, and embodiment-aware validation. The most credible systems will improve quickly in imagination, carefully in deployment, and transparently under control. [Source](https://arxiv.org/abs/2602.11075) [Source](https://arxiv.org/abs/2604.07833) [Source](https://arxiv.org/abs/2604.19092)

---

## 10. Deployment Roadmap

A practical rollout of self-improving agents should proceed in stages. Most organizations should begin with bounded forms of improvement, such as critique-and-retry or memory-guided recovery, before enabling higher-impact changes to workflows, code, or model policies. [Source](https://arxiv.org/abs/2303.17651) [Source](https://arxiv.org/abs/2303.11366)

A four-stage path is often sufficient. First, deploy **single-run refinement** for difficult tasks. Second, add **episodic and distilled memory** for transferable improvements. Third, enable **offline config evolution** for prompts, routing, and tool policies under replay-based evaluation. Fourth, introduce **workflow or system evolution**, and only later consider model-level adaptation where the evaluation system is mature enough to support it. For Physical AI, each stage should include stronger simulation, staged embodiment testing, and external runtime oversight. [Source](https://arxiv.org/abs/2504.15228) [Source](https://arxiv.org/abs/2405.20309) [Source](https://arxiv.org/abs/2602.11075)

---

## 11. Strategic Implications

The long-term value of self-improving agents lies in the economics of compounding adaptation. Systems that can convert operational experience into better prompts, better workflows, better memory, better policies, and eventually better models will outperform static systems in fast-changing environments. The advantage is cumulative rather than one-time. [Source](https://arxiv.org/abs/2603.25681) [Source](https://arxiv.org/abs/2504.15228)

However, the strategic moat will not come from adaptation alone. It will come from **reliable adaptation**: the ability to explain what changed, why it changed, what evidence supported the change, and how the change can be reversed if it underperforms. This is where evaluation, governance, and versioning become as important as agent intelligence itself. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)

---

## 12. Conclusion

Reliable self-improvement is best understood as a systems discipline rather than a single model capability. Foundational work established that agents can improve through self-feedback, reflection, and memory. Recent work broadens that insight into a fuller closed-loop architecture involving lifecycle management, distilled memory, scalable optimization, population-based evolution, and embodied runtime governance. [Source](https://arxiv.org/abs/2303.17651) [Source](https://arxiv.org/abs/2303.11366) [Source](https://arxiv.org/abs/2603.25681)

The central implication is clear: the future of AI agents is neither static intelligence nor unconstrained self-modification. It is **reliable adaptation**—the ability to improve through feedback, memory, evaluation, and controlled change. Teams that master this discipline will build systems that are not only more capable, but more durable, more governable, and more strategically valuable. [Source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Source](https://developers.openai.com/api/docs/guides/agent-evals)

---

# References

1. Madaan, A., et al. (2023). **Self-Refine: Iterative Refinement with Self-Feedback**. arXiv. https://arxiv.org/abs/2303.17651  
2. Shinn, N., et al. (2023). **Reflexion: Language Agents with Verbal Reinforcement Learning**. arXiv. https://arxiv.org/abs/2303.11366  
3. Wang, L., et al. (2023/2025). **A Survey on Large Language Model based Autonomous Agents**. arXiv. https://arxiv.org/abs/2308.11432  
4. Anthropic. **Building Effective AI Agents**. https://www.anthropic.com/research/building-effective-agents  
5. Anthropic. **Demystifying Evals for AI Agents**. https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents  
6. OpenAI Developers. **Evaluate Agent Workflows**. https://developers.openai.com/api/docs/guides/agent-evals  
7. Yang, H., et al. (2026). **Self-Improvement of Large Language Models: A Technical Overview and Future Outlook**. arXiv. https://arxiv.org/abs/2603.25681  
8. Xing, V., et al. (2026). **Experiential Reflective Learning for Self-Improving LLM Agents**. arXiv. https://arxiv.org/abs/2603.24639  
9. Jayaram, K. R., et al. (2026). **Trajectory-Informed Memory Generation for Self-Improving Agentic Systems**. arXiv. https://arxiv.org/abs/2603.10600  
10. Li, H., et al. (2026). **Scaling Prompt Learning for Self-Improving Language Model Agents**. arXiv. https://arxiv.org/abs/2604.04247  
11. He, S., et al. (2026). **Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization**. arXiv. https://arxiv.org/abs/2604.20714  
12. Weng, Z., et al. (2026). **Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing**. arXiv. https://arxiv.org/abs/2602.04837  
13. Robeyns, M., et al. (2025). **A Self-Improving Coding Agent**. arXiv. https://arxiv.org/abs/2504.15228  
14. Patel, A., et al. (2024). **Large Language Models Can Self-Improve at Web Agent Tasks**. arXiv. https://arxiv.org/abs/2405.20309  
15. Yang, J., et al. (2026). **RISE: Self-Improving Robot Policy with Compositional World Model**. arXiv. https://arxiv.org/abs/2602.11075  
16. Feng, T., et al. (2026). **Self-evolving Embodied AI**. arXiv. https://arxiv.org/abs/2602.04411  
17. Wei, B., et al. (2026). **ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents**. arXiv. https://arxiv.org/abs/2603.24018  
18. Zhang, X., et al. (2026). **Evolvable Embodied Agent for Robotic Manipulation via Long Short-Term Reflective Optimization**. arXiv. https://arxiv.org/abs/2604.13533  
19. Qin, X., et al. (2026). **Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action**. arXiv. https://arxiv.org/abs/2604.07833  
20. Psiris, A., et al. (2026). **Foundation Models in Robotics: A Comprehensive Review of Methods, Models, Datasets, Challenges and Future Research Directions**. arXiv. https://arxiv.org/abs/2604.15395  
21. Jiang, F., et al. (2026). **RoboWM-Bench: A Benchmark for Evaluating World Models in Robotic Manipulation**. arXiv. https://arxiv.org/abs/2604.19092  



