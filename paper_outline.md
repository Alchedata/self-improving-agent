Absolutely — I’ll keep **Option C** and fold in the most relevant **recent literature from roughly the last three months**. Below is a fully rewritten white paper draft with **no page limit**, including a new section on **Self-improving Agents for Physical AI**.

---

# **Reliable Self-Improvement for AI Agents**  
## *From Reflection Loops to Eval-Gated Production Systems*

### Abstract

AI agents are moving from static task executors toward adaptive systems that can improve over time. But reliable self-improvement does not emerge from unconstrained autonomy. It emerges from a systems architecture that couples execution, memory, evaluation, optimization, and controlled deployment. This white paper argues that self-improving agents should be understood as **closed-loop systems** that transform traces and outcomes into better future behavior while remaining observable, auditable, and governable. Drawing on foundational work in iterative self-feedback and reflective memory, as well as newer 2026 literature on memory distillation, parallel prompt learning, multi-agent self-optimization, and embodied agent governance, this paper proposes a reference architecture for reliable self-improvement in both digital and physical settings. The core claim is simple: the strategic advantage of next-generation agents will not come from raw autonomy alone, but from **compounding adaptation under evaluation and control**. [Self-Refine](https://arxiv.org/abs/2303.17651) [Reflexion](https://arxiv.org/abs/2303.11366) [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## Executive Summary

Most AI agents in production today are still fundamentally static. They may call tools, retrieve context, and reason over multi-step tasks, but they typically operate with fixed prompts, fixed workflows, and limited ability to systematically learn from prior failures. This creates a widening mismatch between agent design and real operating conditions, where user goals change, interfaces drift, tools break, environments evolve, and new failure modes appear continuously. [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432)

Reliable self-improvement addresses that mismatch by treating improvement as a first-class systems function. In this view, an agent is not just a runtime that solves tasks, but part of a broader adaptive loop that observes traces, evaluates outcomes, distills learnings, proposes updates, and promotes only those changes that pass explicit thresholds. The shift is important: a self-improving agent is not merely a model that “tries again,” but a **governed architecture for iterative improvement**. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

The newest literature strengthens this framing. Recent work suggests that the field is moving beyond single-run reflection toward a fuller lifecycle involving data acquisition, data selection, optimization, inference refinement, and autonomous evaluation. It also suggests that the most valuable memory is not raw trajectory storage, but distilled heuristics, recovery strategies, and optimization guidance retrieved selectively for future tasks. At the same time, new embodied-AI research shows that for Physical AI, self-improvement must be grounded in executability, world models, staged validation, and runtime governance. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600) [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075)

---

## 1. Introduction: Why Static Agents Are No Longer Enough

The first generation of agent systems proved that large models can do more than answer questions: they can plan, use tools, navigate software, write code, and pursue goals over multiple steps. But in most deployments, these capabilities remain operationally brittle. Agents succeed in controlled demos and narrow workflows, then degrade in production as environments shift or edge cases accumulate. The issue is not simply that models make mistakes; it is that the systems around them often have no disciplined way to convert mistakes into better future performance. [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

This problem becomes more severe as organizations push agents into business-critical workflows. A support agent, coding agent, procurement agent, or research agent may appear capable on average while repeatedly failing on certain classes of cases. Without a structured improvement loop, teams operate reactively: a user reports a failure, engineers reproduce it manually, they patch a prompt or workflow, and then hope no other behavior regressed. This mode of operation does not scale, and it becomes particularly fragile as agentic systems become multi-step, multi-tool, or multi-agent. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

The next phase of agent development therefore requires a different architecture. Rather than treating reasoning as the only source of value, teams need systems that can **adapt reliably over time**. That means coupling the runtime agent to a surrounding control structure for memory, evaluation, optimization, and governance. Reliable self-improvement is thus best understood not as a model trick, but as a product and systems discipline. [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681)

---

## 2. What Reliable Self-Improvement Means

Self-improvement in AI agents is often described too vaguely. In practice, there are at least three distinct levels. The first is **test-time improvement**, where an agent critiques and refines its own output during a single run. The second is **system-level improvement**, where the agent or platform updates prompts, routing policies, memory schemas, or orchestration logic based on accumulated experience. The third is **model-level improvement**, where the system generates or selects data that later improves underlying policies or model weights. A reliable white paper should keep these levels separate because they differ significantly in cost, risk, and governance needs. [Self-Refine](https://arxiv.org/abs/2303.17651) [Reflexion](https://arxiv.org/abs/2303.11366) [Large language models can self-improve at web agent tasks](https://arxiv.org/abs/2405.20309)

The foundational literature already showed that substantial gains can come without retraining. Self-Refine demonstrated that a model can generate feedback on its own output and iteratively improve it, reporting broad gains across multiple tasks. Reflexion extended this idea by using verbal reinforcement and episodic memory, showing that language agents can learn from feedback without direct weight updates. These papers established that meaningful improvement can happen at inference time through critique, reflection, and retained lessons. [Self-Refine](https://arxiv.org/abs/2303.17651) [Reflexion](https://arxiv.org/abs/2303.11366)

The more recent literature sharpens the point. A March 2026 systems overview proposes a unified lifecycle for self-improving language systems built around data acquisition, data selection, model optimization, inference refinement, and autonomous evaluation. This is an important conceptual upgrade because it reframes self-improvement as a **multi-stage closed loop**, not just a recursive prompt technique. Reliable self-improvement therefore means more than “the agent revises itself.” It means the entire system can detect opportunities to improve, generate change candidates, and validate those changes against explicit criteria before they affect real users. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681)

A concise definition follows from this: **a reliable self-improving agent is an agentic system that can convert execution outcomes into validated future improvements across outputs, policies, memory, workflows, or models, while remaining bounded by explicit evaluation and governance constraints.** [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 3. What the Latest Literature Changed

The past three months of research suggest that the field has matured in three notable ways. First, it is increasingly clear that **reflection alone is not enough**. The strongest recent work treats self-improvement as a lifecycle involving memory extraction, optimization, and evaluation, not simply critique-and-revise loops. Second, memory is being reconceived as **distilled and retrievable guidance**, rather than generic logs or long conversational histories. Third, the unit of optimization is expanding from single prompts to entire agent graphs, including tools, workflows, and inter-agent structures. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600) [Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization](https://arxiv.org/abs/2604.20714)

Recent results also indicate that self-improvement is becoming more parallel and collective. Combee shows that prompt learning for agentic systems can be scaled across many traces and many agents without degrading quality, while Group-Evolving Agents argues that self-improvement can be more effective when a **group** rather than an isolated agent is treated as the evolutionary unit. These developments matter because they move the field away from a lone-agent narrative and toward a portfolio-style view of optimization, where many variants produce evidence and only the strongest are promoted. [Scaling Prompt Learning for Self-Improving Language Model Agents](https://arxiv.org/abs/2604.04247) [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837)

For embodied and robotic systems, the literature also becomes more explicit about what “improvement” must mean in the physical world. Physical AI adds constraints that are largely absent from digital agents: unsafe actions can damage hardware, real-world trial-and-error is expensive, simulation may fail to capture real contact dynamics, and visually plausible imagined trajectories may still be physically impossible to execute. As a result, recent physical-AI papers emphasize imagination-based learning, experience transfer, runtime governance, and executability-centered evaluation. [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075) [ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents](https://arxiv.org/abs/2603.24018) [RoboWM-Bench](https://arxiv.org/abs/2604.19092)

### Recent literature at a glance

| Paper | Date | Most useful implication |
|---|---:|---|
| [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) | Mar 26, 2026 | Use a closed-loop lifecycle, not just reflection |
| [Experiential Reflective Learning](https://arxiv.org/abs/2603.24639) | Mar 25, 2026 | Distill transferable heuristics from experience |
| [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) | Mar 11, 2026 | Store provenance-rich strategy and recovery guidance |
| [Combee](https://arxiv.org/abs/2604.04247) | Apr 5, 2026 | Scale prompt learning across many traces |
| [TPGO](https://arxiv.org/abs/2604.20714) | Apr 22, 2026 | Optimize full agent graphs, not just prompts |
| [Group-Evolving Agents](https://arxiv.org/abs/2602.04837) | Feb 4, 2026 | Learn collectively through shared exploration |
| [RISE](https://arxiv.org/abs/2602.11075) | Feb 11, 2026 | Improve robot policies in imagination, not only on hardware |
| [ELITE](https://arxiv.org/abs/2603.24018) | Mar 25, 2026 | Transfer self-reflective strategies across embodied tasks |
| [EEAgent](https://arxiv.org/abs/2604.13533) | Apr 15, 2026 | Use long/short-term reflective optimization in robotics |
| [Runtime Governance for Embodied Agents](https://arxiv.org/abs/2604.07833) | Apr 9, 2026 | Externalize safety and control at runtime |
| [RoboWM-Bench](https://arxiv.org/abs/2604.19092) | Apr 21, 2026 | Evaluate physical executability, not just realism |

---

## 4. A Reference Architecture for Reliable Self-Improvement

A robust self-improving agent should be designed as a **three-plane architecture**: a runtime plane, a learning plane, and an optimization-and-governance plane. This structure extends earlier evaluator-optimizer designs into a fuller production system. It also aligns with the latest lifecycle view of self-improvement, in which execution and improvement are related but not collapsed into one opaque loop. [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681)

The **runtime plane** handles live user work. It includes planning, retrieval, tool use, action selection, and response generation. The key design principle here is simplicity. Anthropic’s practical guidance remains useful: start simple, prefer transparency, and add complexity only when it produces measurable gains. This matters even more in self-improving systems, because if the runtime is already too entangled, later optimization becomes difficult to debug and validate. [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)

The **learning plane** ingests traces from the runtime and converts them into usable learning artifacts. This is where recent memory-centric work becomes important. Rather than storing everything, the system should distill heuristics, extract successful and failed patterns, identify recoveries, and preserve provenance so future retrieval remains grounded. In practical terms, the learning plane should answer questions such as: what worked, what failed, what could have prevented failure, and under what conditions should that lesson be applied again? [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600)

The **optimization-and-governance plane** proposes and tests changes. These changes may affect prompts, routing policies, tools, workflows, memory schemas, or orchestration code. The important shift in recent work is that this plane increasingly treats the agent system itself as a structured object to optimize. In TPGO, agents, tools, and workflows are modeled as nodes in a textual parameter graph; in Combee, prompt learning scales across many traces and parallel agents; in Group-Evolving Agents, experience sharing across a population drives stronger progress than isolated evolutionary branches. This suggests that reliable self-improvement should be organized around **versioned, testable system artifacts**, not ad hoc edits. [Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization](https://arxiv.org/abs/2604.20714) [Scaling Prompt Learning for Self-Improving Language Model Agents](https://arxiv.org/abs/2604.04247) [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837)

### Reference architecture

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
                                   │
                                   ▼
                            back to runtime
```

### Visual reference: evaluator-optimizer pattern

![Evaluator-optimizer workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F14f51e6406ccb29e695da48b17017e899a6119c7-2401x1000.png&w=3840&q=75)

*Figure: Evaluator-optimizer workflow illustration.* Source: [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)

---

## 5. Memory Distillation and Transferable Heuristics

One of the clearest lessons from the newest literature is that self-improvement depends less on storing large amounts of history than on extracting the **right abstractions** from experience. A raw trajectory may be useful for debugging, but it is often a poor unit of memory for future action. It is too long, too specific, and too noisy. What scales better is distilled guidance: a principle, a heuristic, a recovery tactic, or an optimization hint that can transfer across related tasks. [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600)

This shift is visible across multiple recent systems. ERL reflects on task trajectories and outcomes to generate heuristics, then retrieves relevant heuristics at test time to guide action. Trajectory-Informed Memory Generation extracts strategy tips from successful patterns, recovery tips from failure handling, and optimization tips from inefficient-but-successful executions, with strong gains on AppWorld. ELITE brings a similar idea to embodied tasks by building a strategy pool through self-reflective knowledge construction and applying it through intent-aware retrieval. Together, these systems suggest a shared design principle: **the best memory for self-improving agents is curated, typed, and selectively retrieved**. [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600) [ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents](https://arxiv.org/abs/2603.24018)

For production systems, this has direct architectural consequences. Memory should not be a monolith. It should include at least episodic evidence, distilled heuristics, recovery guidance, and provenance metadata linking each learning artifact to the tasks and traces from which it came. Selective retrieval is also critical. Recent work shows that blindly injecting prior experience can degrade performance, while targeted retrieval can improve success and reliability. Reliable self-improving agents should therefore treat memory as a **learning artifact store**, not merely a long-term conversation log. [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) [Trajectory-Informed Memory Generation for Self-Improving Agentic Systems](https://arxiv.org/abs/2603.10600) [Reflexion](https://arxiv.org/abs/2303.11366)

---

## 6. Optimizer Control Planes: From Prompt Tuning to System Evolution

Early self-improvement methods focused on making one model or one prompt better. The latest work suggests that this framing is now too narrow. In modern agent systems, the objects being optimized increasingly include prompts, tools, workflow graphs, inter-agent handoffs, and even the optimizer itself. That means self-improvement needs a proper **control plane** for proposing, evaluating, and versioning changes across the whole agent stack. [Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization](https://arxiv.org/abs/2604.20714)

Combee is especially relevant for production settings because it addresses a practical bottleneck: how to learn prompts from a large number of traces efficiently. Its contribution is not merely higher accuracy, but a more scalable improvement process, showing that self-improvement increasingly needs to operate over **many traces and many agents in parallel** rather than a single recursive loop. This reinforces a broader point: reliable self-improvement is as much an infrastructure problem as a reasoning problem. [Scaling Prompt Learning for Self-Improving Language Model Agents](https://arxiv.org/abs/2604.04247)

TPGO extends the optimization scope further by representing a multi-agent system as a textual parameter graph whose nodes—agents, tools, and workflows—can all be optimized. The framework derives “textual gradients” from execution traces and uses prior optimization experience to become better at proposing future updates. This is a powerful idea for white-paper architecture because it reframes the agent stack as a collection of modular, inspectable, optimizable units rather than a monolithic prompt. [Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization](https://arxiv.org/abs/2604.20714)

Group-Evolving Agents adds a complementary insight: in some domains, especially coding, the best unit of evolution may be a **group** rather than an isolated agent. By sharing experience across a population, the system can convert exploratory diversity into stronger long-term progress. The broader lesson is that future self-improving systems may increasingly resemble governed portfolios of agent variants competing and sharing evidence, rather than one agent endlessly rewriting itself in place. [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837)

---

## 7. Evaluation as the Control Layer

If self-improvement is the ability to change, evaluation is the discipline that determines whether that change is good. This is why evaluation should be described not as an accessory to self-improving agents, but as their **control layer**. Without evaluation, a self-improving system is merely self-modifying. That distinction matters because changes can easily create the illusion of progress while actually introducing regressions, bias, fragility, or unsafe behavior. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

Practical guidance from Anthropic and OpenAI converges on several principles. Teams should begin evals early with small but representative task sets. Tasks should be unambiguous and grounded in real failures. Environments should be clean and isolated to prevent shared-state flakiness. Grading should combine deterministic checks, model-based judgment, and human review where necessary. And transcripts should be inspected regularly, because many bad metrics come not from agent failures but from grading bugs or harness constraints. These practices are especially important in self-improving systems because such systems can quickly overfit to flawed evaluators if the control layer is weak. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

The latest research reinforces this. The March 2026 lifecycle paper makes autonomous evaluation a central layer spanning all stages of improvement. Group-Evolving Agents uses staged evaluation to gate promotion across evolved variants. Even recent embodied-AI governance work explicitly separates execution authority from policy oversight, which is effectively evaluation in the loop. The implication for enterprise architecture is clear: the most defensible self-improving systems will be those that can show not only what changed, but why it was promoted, what evidence supported it, and what rollback path exists if it fails in deployment. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837) [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833)

### Visual reference: eval-driven iteration

![Multi-turn eval process](https://www-cdn.anthropic.com/images/4zrzovbb/website/bd42e7b2f3e9bb5218142796d3ede4816588dec0-4584x2834.png)

*Figure: multi-turn evaluation process illustration.* Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 8. Self-Improving Agents for Physical AI

Physical AI changes the meaning of self-improvement. In digital systems, a bad action may produce a wrong answer, a wasted API call, or a frustrating user experience. In embodied systems, a bad action can also cause unsafe motion, dropped objects, damaged hardware, costly resets, or failure under real-world uncertainty. For that reason, self-improvement for Physical AI cannot be defined only as “better task success.” It must also mean **safer, more physically grounded adaptation under embodiment constraints**. [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075) [Self-evolving Embodied AI](https://arxiv.org/abs/2602.04411) [Foundation Models in Robotics](https://arxiv.org/abs/2604.15395)

A useful way to understand the challenge is to note that embodied agents face a triple gap. They must bridge the gap between semantic understanding and physical execution, the gap between simulation or imagined futures and actual contact dynamics, and the gap between autonomous decision-making and enforceable runtime safety. Recent work increasingly treats these not as side issues, but as the core system-design problems of embodied intelligence. [ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents](https://arxiv.org/abs/2603.24018) [RoboWM-Bench](https://arxiv.org/abs/2604.19092) [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833)

The strongest recent evidence for self-improvement in robotics comes from systems that reduce reliance on unsafe or expensive real-world exploration. RISE is especially important because it improves robot policies through a compositional world model and value-guided imagined rollouts, allowing policy improvement in “imaginary space” rather than only through physical interaction. This is a powerful architectural lesson: for Physical AI, the analogue of an offline sandbox is often a **world-model layer** that enables policy refinement before limited real-world validation. [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075)

At the same time, embodied agents appear to benefit from the same memory-distillation trend seen in digital agents, but with a stronger emphasis on task intent and environmental grounding. ELITE shows that embodied systems can continuously learn from interaction experiences by constructing reusable strategies and retrieving them for procedurally similar tasks. EEAgent similarly uses long and short-term reflective optimization to refine prompts and planning logic based on accumulated experience. These results suggest that embodied self-improvement should rely not on replaying raw episodes, but on building a **strategy pool grounded in action consequences, task structure, and object interaction**. [ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents](https://arxiv.org/abs/2603.24018) [Evolvable Embodied Agent for Robotic Manipulation via Long Short-Term Reflective Optimization](https://arxiv.org/abs/2604.13533)

Just as important, recent governance work argues that embodied systems need a separation between agent cognition and execution oversight. The proposed runtime governance layer performs policy checking, capability admission, monitoring, rollback handling, and human override outside the agent’s internal loop. This is crucial for reliable self-improving Physical AI, because an agent that can adapt its own behavior but cannot be externally constrained is not trustworthy enough for real-world deployment. In physical settings, **governance cannot remain an afterthought embedded in prompts**; it must exist as an explicit runtime boundary. [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833)

Evaluation also becomes more demanding in Physical AI. A growing problem in embodied AI is that world models and video generators can produce outputs that look realistic while still violating physical laws or failing when converted into robot actions. RoboWM-Bench makes this concern explicit by evaluating whether generated behaviors can be turned into executable manipulations that accomplish intended tasks. Its main contribution is conceptual as much as empirical: visual plausibility is not enough. For self-improving Physical AI, the correct target is **embodiment-grounded executability**. [RoboWM-Bench](https://arxiv.org/abs/2604.19092)

The broader lesson is that self-improving Physical AI should be built around four principles. First, learn as much as possible in imagined or simulated space before acting in the world. Second, convert embodied trajectories into reusable strategies rather than raw logs. Third, externalize runtime governance so safety and override remain enforceable even as policies evolve. Fourth, evaluate improvements by what can be executed safely and successfully on real embodiments, not only by perception quality or offline scores. These principles are consistent with the broader self-evolving embodied AI vision now emerging in the literature. [Self-evolving Embodied AI](https://arxiv.org/abs/2602.04411) [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075) [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833)

### Reference extension for Physical AI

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
              │
              ▼
      Versioned policy/prompt/workflow update
```

In short, self-improving Physical AI is not just digital self-improvement with motors attached. It is a more constrained and more consequential form of adaptation, where memory, world modeling, policy optimization, runtime governance, and evaluation must all be more tightly integrated. The systems that win in this domain are likely to be those that improve quickly in imagination, cautiously in deployment, and transparently under external control. [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075) [ELITE: Experiential Learning and Intent-Aware Transfer for Self-Improvement in Embodied Agents](https://arxiv.org/abs/2603.24018) [RoboWM-Bench](https://arxiv.org/abs/2604.19092)

---

## 9. Deployment Roadmap: From Safe Refinement to System Evolution

Not every organization should begin with the same level of self-improvement. A practical rollout starts with bounded mechanisms that improve single runs or small policies, and only later expands into workflow evolution, system graph optimization, or model adaptation. This sequencing matters because the maturity of the evaluation system should generally precede the maturity of the improvement engine. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

A sensible first stage is **single-run refinement**: critique, revise, and retry only for hard tasks or high-value outputs. The next stage is **episodic learning**, where prior failures and recoveries are distilled into guidance and retrieved for similar future tasks. A third stage enables **config adaptation**, where prompts, routing, or tool policies are updated offline through replay and benchmark gating. Beyond that, organizations can explore **workflow and code evolution**, where orchestration logic itself becomes improvable. Only after the organization is strong at measurement, rollback, and controlled promotion should it seriously consider more ambitious **model-level adaptation** using self-generated data or fine-tuning. [Self-Refine](https://arxiv.org/abs/2303.17651) [Reflexion](https://arxiv.org/abs/2303.11366) [A Self-Improving Coding Agent](https://arxiv.org/abs/2504.15228) [Large language models can self-improve at web agent tasks](https://arxiv.org/abs/2405.20309)

For Physical AI, the roadmap should be even more conservative. Improvement should begin in simulation or world-model space, then pass through limited embodied trials with strong runtime oversight before broader rollout. The more the agent can modify action policies or embodiment-sensitive behavior, the more essential it becomes to externalize governance, validate executability, and preserve human override. [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075) [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833) [RoboWM-Bench](https://arxiv.org/abs/2604.19092)

---

## 10. Strategic Implications

The strategic value of self-improving agents does not lie in the spectacle of autonomous self-rewriting. It lies in the economics of compounding improvement. Systems that can convert operational experience into better prompts, better routing, better memory, better workflows, and eventually better models will adapt faster than static systems in dynamic environments. This is likely to become a major competitive differentiator across software, research, operations, and robotics. [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [A Self-Improving Coding Agent](https://arxiv.org/abs/2504.15228)

But the moat will not come from adaptation alone. It will come from **reliable adaptation**. The strongest systems will be those that can explain what they changed, why they changed it, what evidence supported the change, what risks were considered, and how the change can be rolled back if it underperforms. In other words, the winning architecture is not just an agent that learns, but an organization-wide platform for learning under control. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

This is especially true as agents move from purely digital workflows into embodied and industrial ones. Once agent behavior affects physical execution, logistics, robotics, or autonomous machinery, the threshold for trustworthy improvement rises sharply. The future therefore belongs not to unconstrained autonomy, but to systems that can combine world models, experience distillation, runtime governance, and embodiment-grounded validation into one coherent improvement stack. [Foundation Models in Robotics](https://arxiv.org/abs/2604.15395) [Harnessing Embodied Agents: Runtime Governance for Policy-Conditioned Action](https://arxiv.org/abs/2604.07833)

---

## Conclusion

Reliable self-improvement is best understood as a systems discipline, not a single algorithmic trick. The foundational literature established that agents can improve through critique, reflection, and memory without immediate retraining. The latest literature extends that insight into a fuller closed-loop architecture involving lifecycle management, distilled memory, scalable optimization, multi-agent evolution, and autonomous evaluation. For Physical AI, the same principle holds under stricter conditions: improvement must be bounded by world models, runtime governance, and executable validation in the real world. [Self-Refine](https://arxiv.org/abs/2303.17651) [Reflexion](https://arxiv.org/abs/2303.11366) [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) [RISE: Self-Improving Robot Policy with Compositional World Model](https://arxiv.org/abs/2602.11075)

The central implication is clear. The future of AI agents is not static intelligence, and it is not unconstrained self-modification. It is **reliable adaptation**: the ability to improve over time through feedback, memory, evaluation, and controlled change. Teams that master this discipline will build agent systems that are not only more capable, but more durable, governable, and strategically valuable. [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)

---

## Selected Sources

| Theme | Source |
|---|---|
| Foundational refinement | [Self-Refine](https://arxiv.org/abs/2303.17651) |
| Reflective memory | [Reflexion](https://arxiv.org/abs/2303.11366) |
| Agent survey | [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) |
| Practical architecture | [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) |
| Practical evaluation | [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) |
| Eval workflow | [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals) |
| Closed-loop synthesis | [Self-Improvement of Large Language Models](https://arxiv.org/abs/2603.25681) |
| Distilled heuristics | [Experiential Reflective Learning](https://arxiv.org/abs/2603.24639) |
| Trajectory-derived guidance | [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) |
| Scaled prompt learning | [Combee](https://arxiv.org/abs/2604.04247) |
| Agent-graph optimization | [TPGO](https://arxiv.org/abs/2604.20714) |
| Group evolution | [Group-Evolving Agents](https://arxiv.org/abs/2602.04837) |
| Coding self-improvement | [A Self-Improving Coding Agent](https://arxiv.org/abs/2504.15228) |
| Web-agent self-improvement | [Large language models can self-improve at web agent tasks](https://arxiv.org/abs/2405.20309) |
| Physical AI via imagination | [RISE](https://arxiv.org/abs/2602.11075) |
| Embodied self-evolution | [Self-evolving Embodied AI](https://arxiv.org/abs/2602.04411) |
| Embodied experiential learning | [ELITE](https://arxiv.org/abs/2603.24018) |
| Reflective robotic prompts | [EEAgent](https://arxiv.org/abs/2604.13533) |
| Embodied governance | [Harnessing Embodied Agents](https://arxiv.org/abs/2604.07833) |
| Robotics foundation model review | [Foundation Models in Robotics](https://arxiv.org/abs/2604.15395) |
| Embodiment-grounded world-model eval | [RoboWM-Bench](https://arxiv.org/abs/2604.19092) |


