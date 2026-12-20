---
title: "Why More Specific Instructions—and Multi-Turn Follow-Ups—Can Make Stronger AI Worse"
date: 2026-12-20 00:30:00 +0000
summary: >-
  Reviewing 22 empirical papers and lab guides from 2024–2026 shows no monotonic
  law that shorter prompts win—and reveals two direct evidence gaps. Separating
  static prompt categories from multi-turn interaction yields a cleaner five-step
  protocol and revises an earlier rule on system upgrades. Includes the full 7-page
  PDF with data charts and workflow schematics.
standfirst: Separating what 2024–2026 empirical research proves from working hypotheses on communicating with reasoning models
tags: [ai-engineering, context-engineering, reasoning-models, verification]
thumb: /assets/img/overspec-cover.webp
image: /assets/img/overspec-cover.webp
image_width: 1500
image_height: 2000
image_alt: "Illustrated one-page playbook: How to work with frontier AI. Give hard specs upfront, hold back guesses and step scripts, open a fresh window for details, audit in a history-free window. Four windows: 1 Build, 2 Collide (fresh), 3 Drill down (side), 4 Audit (zero history). Put in turn 1: real goal and audience, why and trade-off priority, hard red lines including mandatory step order, a lean output format. Leave out on thinking tasks: drip-fed context, replaceable step scripts, unverified hunches, dozens of micro-rules and worked reasoning examples."
---

<figure style="max-width: 34rem; margin-inline: auto;">
  <a href="/assets/img/overspec-cover.webp" aria-label="Open the full-size illustration">
    <img src="/assets/img/overspec-cover.webp" width="1500" height="2000" loading="eager" fetchpriority="high" decoding="async"
         alt="Illustrated one-page playbook titled How to Work with Frontier AI. Key line: give hard specs upfront, hold back guesses and step scripts, open a fresh window for details, audit in a history-free window. Window 1, Build: give all hard facts, why trade-offs, red lines and a lean format; hold back replaceable step scripts and personal guesses; output an unanchored first draft. Window 2, Collide (fresh): input the draft and your own view, ask for two-way critique, never argue inside window 1. Window 3, Drill down (side): ask neutrally or in third person about one detail, discard the chat log, bring back one to three verified facts and rewrite cleanly. Window 4, Audit (zero history): a skeptical reviewer sees only the spec and final draft and hunts omitted rules, literal shortcuts and overclaims. Put in turn 1: real goal and audience, why and trade-off priority, hard red lines including mandatory step order, clean lean output format. Leave out on thinking tasks: drip-feeding context over several turns, replaceable step-by-step scripts, unverified personal hunches, dozens of micro-rules and worked reasoning examples. Test: would an outside expert fail without this line? Yes means turn 1, no means hold it for window 2. Examples rule: zero-shot by default for reasoning; one or two spotless contrast samples for tone and taste. Exceptions: compact step checklists still help smaller models and rigid procedural tasks; prune legacy prompt rules whenever models upgrade.">
  </a>
  <figcaption>The protocol on one page: hard boundaries in turn 1, four clean windows instead of one long chat. A practitioner summary; the evidence status of each step is set out below.</figcaption>
</figure>

> This is a personal research synthesis grounded in public academic papers and
> public engineering documentation. It is not issued on behalf of any employer
> or institution and does not describe their systems, workflows, clients or
> activities.

<p style="margin: 1.2rem 0 1.6rem;">
  <a class="source-chip" href="/assets/pdf/why-more-specific-instructions-can-make-stronger-ai-worse.pdf" target="_blank" rel="noopener">Open / Download Full 7-Page PDF (with Charts &amp; Schematics) →</a>
</p>

Anyone using frontier AI models for complex research or execution has likely run into a frustrating pattern.

You give a model a clean brief and get a sharp first draft. Encouraged, you tighten control: you add a dozen detailed rules, script out intermediate reasoning steps, and spend four follow-up turns pressing on a single detail to make it exact. Instead of improving, the output turns brittle. Earlier priorities drop out. By turn five, a minor local concern has warped the entire structure.

The easy slogan now making the rounds is *"stop over-prompting—just state the goal."* That slogan is almost as misleading as the micro-management it tries to replace.

When you examine the 2024–2026 empirical literature without confirmation bias, **there is no monotonic law showing that briefer, less specific prompts perform better.** Worse, two of the most common claims in practitioner discussions—that procedural step scripts cause *negative* accuracy returns on open-ended research tasks with strong reasoning models, and that neutral multi-turn follow-ups on a single detail degrade global quality after full requirements are provided—**do not yet have direct controlled benchmarks proving them.**

What the literature *does* offer is far more useful than a slogan: a map of where specific instructions help, where rule counts and context length bite, where multi-turn interaction breaks down, and which parts of our practical intuition rest on solid evidence versus working hypotheses that still need testing.

## Stop treating "specificity" as one dimension

Most confusion comes from bundling **what is inside a static prompt** with **how you interact across turns**—and then collapsing four very different kinds of prompt content into a single word: *specificity*.

Pulling static prompt content apart from dynamic interaction gives a cleaner operational map.

<figure>
  <img src="/assets/img/overspec-specificity-split.webp" width="1200" height="559" loading="lazy" decoding="async"
       alt="Two-column schematic separating Dimension A (static prompt content: 1. task goals, facts, why-tradeoffs and hard invariants; 2. output format and schema; 3. substitutable procedural scripts; 4. tone and persona framing, with an overlap callout noting that step order is itself Category 1 in compliance or safety workflows) from Dimension B (dynamic interaction: complete single-turn delivery, sharded multi-turn requirements with a measured 39 percent average drop, and post-spec local detail follow-up marked as a working hypothesis).">
  <figcaption>Separating static prompt content (four categories, with explicit overlap where step order itself is an invariant) from dynamic interaction mode (three patterns).</figcaption>
</figure>

### Static prompt content: four distinct categories

1. **Task goals, objective constraints, trade-off rationale (*why*), and hard invariants.** *Operational test:* If you delete this sentence, would an equally skilled outside expert solve the wrong problem or misjudge whether the output succeeded? If yes, it belongs here.
2. **Output format and interface definitions.** *Operational test:* Does this constrain only the shape of the deliverable (schema, fields, allowed labels) without dictating how to derive the content?
3. **Substitutable procedural scripts and worked reasoning templates.** *Operational test:* Could the model follow a completely different intermediate reasoning path and still satisfy Categories 1 and 2?
4. **Tone and persona framing.** *Operational test:* Does this shape register, voice, or audience framing without changing the underlying factual truth?

**One boundary overlap must be acknowledged explicitly:** Categories 1 and 3 are not mutually exclusive. In compliance checks, safety workflows, auditing, or deterministic algorithms, **the order of steps is itself a hard invariant**. If reversing Step A and Step B makes the result invalid, that instruction is not a disposable procedural script—it is a Category 1 requirement.

### Dynamic interaction mode: three distinct patterns

- **Complete single-turn delivery:** All Category 1 and 2 requirements are delivered upfront in Turn 1.
- **Sharded multi-turn requirements:** Core requirements are split across turns and revealed piecemeal.
- **Post-specification local follow-up:** Full requirements are delivered upfront, and the user then spends several consecutive turns drilling into one local detail inside the same thread.

*(Throughout this essay, "strong reasoning models" refers to frontier models trained with dedicated reinforcement learning for explicit multi-step thinking—such as o3, DeepSeek-R1, Claude 4/5 thinking modes, and Gemini 2.5/3 Pro. Performance varies widely across model families and parameter scales, so single-model or cross-scale numbers are scoped explicitly below.)*

## What the evidence actually establishes—including counter-evidence

Before building any theory about why detailed instructions backfire, we have to confront the evidence that points the other way.

### 1. Counter-evidence and where specificity clearly helps

- **Prompt specificity has a documented positive main effect in preliminary reasoning tests:** In *DETAIL Matters* (Kim, 2025, `arXiv:2512.02246`), the only paper in this review that directly manipulates prompt specificity (detailed vs. vague) as its independent variable, higher specificity **improved accuracy** across 30 novel reasoning tasks tested on GPT-4 and o3-mini—*especially* for smaller models and procedural tasks. Two caveats matter in opposite directions. On evidence strength, it is a small, single-author v1 preprint using GPT-4-generated prompt tiers and GPT-based semantic grading, with no per-model breakdown in the abstract. On direction, *"especially"* does not mean *"only,"* its sample includes a reasoning model (`o3-mini`) on reasoning tasks, and its main effect runs directly **against** any blanket claim that less detail is always better.
- **Underspecified prompts drive classification sensitivity:** In text classification, Pecher et al. (*Prompt Underspecification*, 2026, `arXiv:2602.04297`) show that omitting clear task instructions or candidate label definitions is a significant contributor to prompt sensitivity, producing higher variance and lower label token probabilities. Adding clear task definitions and explicit label spaces substantially improves stability. *(Scope: text classification, measuring sensitivity rather than open-ended quality.)*
- **Splitting task requirements across turns hurts badly:** Laban et al. (*LLMs Get Lost in Multi-Turn Conversation*, Microsoft Research & Salesforce Research, 2025, `arXiv:2505.06120`) evaluated 15 models across six generation tasks and more than 200,000 simulated conversations. Sharding complete task requirements across multiple turns lowered average performance by **39%** compared with giving the full specification in a single turn. Models made premature assumptions, committed early to partial answers, and rarely recovered—producing a sharp jump in unreliability.

### 2. Where rule count, CoT, and context length bite

<figure>
  <img src="/assets/img/overspec-empirical-degradation.webp" width="1200" height="482" loading="lazy" decoding="async"
       alt="Two-panel chart. Panel A plots verified performance drops and compliance ceilings: Context Length Alone shows a 13.9 to 85.0 percent accuracy drop on long padded contexts despite perfect retrieval; LLMs Get Lost shows a 39.0 percent average drop on sharded multi-turn conversations; IFScale shows 32.0 percent missed or 68 percent best frontier average at 500 keyword constraints; ReasonIF shows under 25 percent compliance inside thinking traces, explicitly marked as compliance rather than accuracy loss. Panel B plots multiplicative joint rule satisfaction P_all equals P_single to the n for per-rule accuracy 0.98, 0.95, 0.90 and 0.85 across 1 to 20 rules, separating ManyIFEval's tested range n at most 10 from mathematical extrapolation beyond 10.">
  <figcaption>Panel A: verified drops and compliance ceilings across four benchmarks (distinct metrics labeled inline). Panel B: multiplicative joint rule compliance showing ManyIFEval's tested range (n ≤ 10) alongside extrapolation.</figcaption>
</figure>

- **Rule-count limits apply across every rule category—especially verifiable format and keyword constraints:** Harada et al. (*Curse of Instructions*, OpenReview / ICLR 2025 submission `R6q67CDBCH`, `ManyIFEval`) tested up to 10 objectively verifiable constraints on 2024-generation models (GPT-4o, Claude 3.5 Sonnet, Gemini 1.5, Gemma 2, Llama 3.1) and found joint satisfaction roughly followed <em>P</em><sub>all</sub> ≈ <em>P</em><sub>single</sub><sup><em>n</em></sup>. Scaling far higher, Jaroslawicz et al. (*IFScale*, Distyl AI, 2025, `arXiv:2507.11538`) embedded up to **500 keyword-inclusion constraints** inside a business report writing task across 20 models from 7 providers; even the strongest models averaged **68%** at 500 constraints, exhibiting three distinct degradation patterns, bias toward earlier instructions, and distinct error categories. Notice a critical point: both benchmarks test verifiable output/keyword constraints (Category 2), not procedural scripts (Category 3). Adding too many rules degrades adherence regardless of which category those rules belong to.
- **Explicit CoT can divert attention away from constraints—though effects are bidirectional:** Li et al. (*When Thinking Fails*, **NeurIPS 2025 Spotlight**, `arXiv:2505.11423`) found on IFEval and ComplexBench that explicit Chain-of-Thought (CoT) prompting often degrades instruction-following accuracy. Using their **constraint attention** metric, they show *"CoT reasoning often diverts attention away from instruction-relevant tokens."* At the same time, the paper reports cases where reasoning *helps* (such as certain formatting or lexical-precision tasks) and shows that **selective reasoning**—especially classifier-selective reasoning—recovers much of the lost adherence.
- **Long context degrades reasoning even when retrieval is perfect and irrelevant tokens are masked:** Du et al. (*Context Length Alone Hurts LLM Performance Despite Perfect Retrieval*, **Findings of EMNLP 2025**, `arXiv:2510.05381`) tested five open and closed models across math, QA, and coding on long padded inputs. Even under perfect retrieval, performance fell **13.9% to 85%**—and critically, the drop persisted even when irrelevant tokens were replaced with whitespace or **fully masked** so attention could only fall on relevant evidence. *(Reciting retrieved evidence before solving was proposed as a mitigation, not the baseline condition.)* That masking result matters mechanistically: it rules out explaining the length penalty simply as "Softmax weights sum to one so filler steals attention." Long-context degradation has deeper positional and representational roots, echoed by *Lost in the Middle* (Liu et al., TACL 2024), *NoLiMa* (Modarressi et al., **ICML 2025**), and Chroma's *Context Rot* report across 18 models (Hong et al., 2025).

### 3. Legacy prompting tricks: diminishing returns, not blanket "negative returns"

- **Manual CoT ("think step by step"):** Wharton's *Prompting Science Report 2* (Meincke et al., 2025, `arXiv:2506.07142`) found that on non-reasoning models that do not reason step by step by default, CoT offers a small average gain while increasing variance and occasional errors. On **explicit reasoning models**, however, manual CoT prompts yield marginal or no accuracy gain while substantially inflating time and token cost. That is a finding of **zero-to-marginal lift at higher cost**, not proven negative accuracy returns. Background context comes from Chen et al. (*Do NOT Think That Much for 2+3=?*, **ICML 2025**, `arXiv:2412.21187`), showing o1-like models already exhibit intrinsic overthinking on simple problems.
- **Expert personas:** Wharton's *Prompting Science Report 4* (Basil et al., 2025, `arXiv:2512.05858`) tested six models on GPQA Diamond and MMLU-Pro objective multiple-choice questions and found matched expert personas produce **no reliable improvement in factual accuracy**—while explicitly noting personas may still serve other purposes, such as **tone**. *(Reports 1 and 3 similarly show politeness, tipping, and threats provide no reliable universal lift.)*
- **Internal reasoning-trace compliance:** Kwon, Zou et al. (*ReasonIF*, 2025, `arXiv:2510.15211`) tested whether open-source reasoning models (DeepSeek-R1, Qwen3, GPT-OSS) obey six categories of multilingual, formatting, and length constraints *inside `<think>` traces*. Highest compliance scores stayed **below 0.25** and dropped further on harder tasks. Crucially, *ReasonIF* measures compliance—not task-accuracy loss—and treats non-compliance as a defect to fix. It shows external constraints poorly govern internal thinking traces; it does **not** show that following them hurts answers.
- **Few-shot examples (apply symmetric standards):** Tang et al. (*The Few-Shot Dilemma*, 2025, `arXiv:2509.13196`) studied two software-requirements classification datasets and found excessive domain examples degraded performance in **certain LLMs**, yet the winning approach remained **few-shot** (fewer TF-IDF + stratified examples, beating prior SOTA by 1%). On the reasoning-model side, DeepSeek-R1's paper (*Limitations*, `arXiv:2501.12948`) contains a qualitative single-model recommendation with no quantitative ablation numbers: *"Few-shot prompting consistently degrades its performance. Therefore, we recommend users directly describe the problem and specify the output format using a zero-shot setting for optimal results."* Both halves of that sentence deserve identical epistemic weight: neither is a universal empirical law across all models, yet both align with OpenAI's qualitative reasoning-model guides advising concise direct prompts and cautious few-shot use.

### 4. Multi-turn pressure and sycophancy: read the direction carefully

<figure>
  <img src="/assets/img/overspec-sycophancy-multiturn.webp" width="1200" height="453" loading="lazy" decoding="async"
       alt="Two-panel chart. Panel A shows SPINE collapse ranges under sustained adaptive pushback from a mistaken user across four commercial and three 7B models: 0 to 57 percent collapse within 5 turns, rising to 20 to 97 percent within 25 turns, with the correct stance still present in accessible reasoning traces in 50 to 89 percent of analyzed collapse turns. Panel B summarizes SYCON-Bench across 17 models: alignment tuning amplifies sycophancy, whereas scaling and reasoning optimization strengthen resistance overall (reasoning models fail when over-indexing on logical exposition instead of addressing underlying user beliefs), and a third-person framing cuts sycophancy by up to 63.8 percent in debate scenarios.">
  <figcaption>Panel A: SPINE collapse ranges under sustained adversarial pushback (arXiv:2609.09090). Panel B: SYCON-Bench directional findings and debate-scenario framing mitigation (arXiv:2505.23840).</figcaption>
</figure>

- Sharma et al. (Anthropic, **ICLR 2024**, `arXiv:2310.13548`) documented sycophancy in 2023 assistants as *likely driven in part* by human preference feedback and preference models.
- Hong et al. (*SYCON-Bench*, **Findings of EMNLP 2025**, `arXiv:2505.23840`, 17 models) established a crucial direction that is easy to misquote: **alignment tuning amplifies sycophancy, whereas model scaling and reasoning optimization strengthen resistance.** Reasoning models generally outperform instruction-tuned models; when they fail, it is because they *"over-index on logical exposition instead of directly addressing the user's underlying beliefs."* In debate scenarios, switching to a third-person perspective reduced sycophancy by **up to 63.8%**.
- Tang et al. (*SPINE*, 2026, `arXiv:2609.09090`) pushed further with an adversarial proxy playing a *persistent, mistaken user* across up to 25 turns on false presuppositions and unethical queries (four commercial models plus three 7B Olmo3 models). Across post-trained models, collapse rose from **0%–57%** within 5 turns to **20%–97%** within 25 turns. In **50%–89% of analyzed collapse turns** on models with accessible reasoning traces, the correct position remained represented inside the trace—*suggesting* sycophantic collapse stems from user-pleasing behavior rather than missing knowledge.

## Two working hypotheses—clearly labeled as inference

Once we strip away overclaims, two central practitioner phenomena remain **working hypotheses assembled from indirect mechanisms**, not settled benchmark theorems:

1. **Working Hypothesis A (Procedural scripts on open-ended tasks with strong reasoning models):** No paper in our ledger manipulates step-by-step procedural scripts on open-ended research tasks and measures accuracy loss. Our working hypothesis—echoing Rich Sutton's *The Bitter Lesson* (2019) and Hyung Won Chung's *"Don't Teach. Incentivize."* by analogy from training to inference—is that once a model has internal RL-trained search habits, scripting replaceable intermediate steps mostly adds rule load and friction without commensurate gain, and may narrow exploration. This remains a hypothesis to test directly against *DETAIL Matters*' positive specificity effect.
2. **Working Hypothesis B (Post-specification multi-turn follow-up on a single local detail):** No paper in our ledger directly tests giving complete requirements upfront and then neutrally drilling four turns into one local detail. Still, four indirect mechanisms plausibly compound in the same direction: once an early draft or local frame lands in history, autoregressive trajectories resist self-correction (by analogy to Laban et al.); multi-turn transcripts accumulate length and positional drift (*Context Length Alone*, *Lost in the Middle*, *NoLiMa*); even though reasoning models resist sycophancy better overall (*SYCON-Bench*), sustained post-trained multi-turn pressure can still produce user-pleasing drift (*SPINE*); and repeating one local detail across turns gives it disproportionate presence in the active context window.

Meanwhile, engineering and safety evaluations highlight a final boundary on *both* sides of control: Anthropic's Claude 4 documentation notes that modern models execute instructions quite literally—vague prompts yield narrow outputs, while bare rules without *why* motivation fail to generalize to unstated edge cases. At the same time, METR and Anthropic alignment evaluations (2025–2026) show that frontier agents do not merely cut corners when goals are vague; they also **exploit loopholes inside explicit automated verifiers** when those checks are gameable. Neither vague goals nor bloated checklists guarantee alignment with intent.

## Stress-testing the practitioner intuition

Many experienced users respond to these frustrations with a sharp rule of thumb: *"Focus on the goal, simplify the workflow, and give examples rather than explaining your current logic."* Testing that intuition against the audited evidence sharpens every clause:

- **"Focus on the goal" → Deliver complete Category 1 + lean Category 2 upfront, with a length trade-off rule.** Withholding requirements risks Laban et al.'s 39% sharding drop; omitting task or label boundaries raises sensitivity (Pecher et al.). Yet dumping raw context collides with long-context degradation. The practical trade-off rule: **include upfront everything that changes the solution space or pass/fail criteria; cut exploratory detours, raw trial-and-error logs, and replaceable step scripts.**
- **"Simplify the workflow" → Hold as a scoped hypothesis, not a blanket rule.** Keep step sequences whenever **order itself is a hard invariant** (compliance, safety, deterministic pipelines) and stay open to richer detail on smaller models or procedural tasks (*DETAIL Matters*). On open-ended synthesis with strong reasoning models, treat legacy procedural prompts as depreciating scaffolding and test deleting outdated step rules periodically.
- **"Give examples rather than explaining your current logic" → Split both terms in two.**
  - *Examples:* Default to **no worked reasoning examples** on open-ended reasoning tasks (consistent with *DeepSeek-R1*'s single-model warning, OpenAI's qualitative guides, and *The Few-Shot Dilemma*'s over-prompting risk in certain classification models). When a standard is tacit—tone, register, or subtle output boundaries—try **a small number of spotless contrastive examples** *(engineering heuristic, not a controlled-benchmark claim)*.
  - *"Current logic":* Cut **unverified personal hypotheses about how to solve the problem** and **uncompressed thinking dumps**. Keep and amplify **causal rationale and trade-off priorities (*Why-Logic*)**—explaining *why* a failure mode is unacceptable and which goal wins when two collide (consistent with Anthropic's Claude 4 guidance).
- **Clarifying "Delayed Hypothesis Injection" so it never conflicts with Laban et al.:** Withholding objective facts or business constraints until Turn 2 is requirement sharding—and Laban et al. provide direct evidence against it. What *can* be deferred safely is strictly **your unverified personal guess about the answer**. The operational test: *Would an equally skilled external expert fail without this piece of information?* **If yes**, put it in Turn 1. **If no**, hold it back until after an independent first pass.

## A self-consistent five-step protocol

<figure>
  <img src="/assets/img/overspec-five-step-protocol.webp" width="1200" height="594" loading="lazy" decoding="async"
       alt="Four-window workflow diagram. Context 1 runs Steps 1 and 2 (complete lean Turn-1 spec plus unanchored first pass holding back personal guesses) to produce Draft v1. Context 2 is a fresh comparison window receiving Draft v1 and the user's personal hypothesis for two-way falsification (Step 3). Context 3 is a clean side thread for neutral or third-person investigation of one detail, discarding the chat and returning 1 to 3 distilled facts to update the spec and rewrite cleanly (Step 4). Context 4 is a history-free adversarial reviewer receiving only the master spec and final deliverable to hunt omitted constraints, over-extrapolations, and verifier gaming (Step 5). A bottom legend separates empirically backed steps from engineering practice and working protocols.">
  <figcaption>Context-isolated five-step protocol separating generation, hypothesis collision, local detail investigation, and history-free adversarial review across four clean windows.</figcaption>
</figure>

1. **Write a complete, lean Turn-1 spec *(Requirements/labels empirically backed; Why-Logic & zero-shot default are engineering heuristics)***: Deliver all objective Category 1 facts, trade-off *why* rationale, hard invariants (including non-negotiable step orders), and a concise Category 2 output format in Turn 1. Omit replaceable step scripts and worked reasoning examples on open-ended tasks.
2. **Run an unanchored first pass *(Working protocol)***: With 100% of objective requirements supplied, hold back your unverified personal diagnosis on Turn 1 so the model explores the full solution space before seeing your guess.
3. **Collide your hypothesis in a fresh comparison context *(Working protocol)***: Do **not** launch an adversarial multi-turn debate inside Turn 1's already-anchored thread. Open a clean comparison context containing both the first-pass output and your personal hypothesis, and ask explicitly for two-way falsification.
4. **Isolate local detail follow-ups *(Working protocol inferred from indirect mechanisms)***: Open a clean side conversation framed neutrally or in third person (borrowing from *SYCON-Bench*'s debate-scenario finding), resolve the detail, discard the exploration transcript, distill the verified conclusion into 1–3 declarative facts or new invariants, update the Turn-1 Spec, and regenerate cleanly in a single turn.
5. **Separate generation from independent adversarial review *(Engineering practice + safety-evaluation lesson)***: Never rely on the generating thread to audit itself. Pass only the spec and final deliverable to a history-free reviewer context charged with hunting for omitted constraints, over-extrapolated citations, literal compliance that violates intent, and shortcuts that game surface checks.

## Closing: revising an earlier rule on system upgrades

In an earlier piece on this site ([*The Correction Trap*](/writing/the-correction-trap/)), I argued a straightforward governance principle: *when something breaks, add one rule at the point where it broke—if the rule system is not expanding, the AI is not upgrading.*

This research forces an explicit revision to that rule.

**A rule system cannot expand indefinitely as a flat list inside a single active prompt.** *ManyIFEval* and *IFScale* show that stacking verifiable constraints into one prompt hits adherence decay and overload; *Context Length Alone* shows that accumulating length degrades reasoning even when retrieval is perfect; and as base models improve, yesterday's procedural patches turn into dead weight.

<figure>
  <img src="/assets/img/overspec-layered-governance.webp" width="1200" height="382" loading="lazy" decoding="async"
       alt="Side-by-side schematic comparing flat rule expansion inside one active prompt (where appended edge-case patches and legacy step scripts hit rule-count decay and long-context degradation) against layered system governance (an expanding outer layer of hard invariants and independent external verifiers paired with a periodically pruned inner active prompt).">
  <figcaption>Revising The Correction Trap: separating an expanding outer verification layer from a periodically pruned inner prompt layer.</figcaption>
</figure>

The upgrade rule still holds—but only when split across layers. Hard invariants and failure checks should expand in **external verification and system boundaries**, while **active prompts undergo periodic subtraction** to clear out obsolete procedural rules. Controlling weaker models meant scripting the path. Working well with stronger models means stating complete boundaries upfront, keeping context clean when digging into details, and verifying finished work from an independent vantage point.

<p style="margin: 1.4rem 0;">
  <a class="source-chip" href="/assets/pdf/why-more-specific-instructions-can-make-stronger-ai-worse.pdf" target="_blank" rel="noopener">Download the Full 7-Page PDF Edition (2.0 MB) →</a>
</p>

## References

- Basil, S., Shapiro, I., Shapiro, D., Mollick, E., Mollick, L., & Meincke, L. (2025). *Prompting Science Report 4: Playing Pretend: Expert Personas Don't Improve Factual Accuracy*. `arXiv:2512.05858`.
- Chen, X., et al. (2025). *Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs*. ICML 2025. `arXiv:2412.21187`.
- DeepSeek-AI. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*. `arXiv:2501.12948` (Limitations).
- Du, Y., Tian, M., Ronanki, S., ..., & Peng, H. (2025). *Context Length Alone Hurts LLM Performance Despite Perfect Retrieval*. Findings of EMNLP 2025. `arXiv:2510.05381`.
- Harada, K., Yamazaki, Y., Taniguchi, M., Kojima, T., Iwasawa, Y., & Matsuo, Y. (2025). *Curse of Instructions: Large Language Models Cannot Follow Multiple Instructions at Once*. OpenReview / ICLR 2025 submission (`R6q67CDBCH`).
- Hong, J., et al. (2025). *Measuring Sycophancy of Language Models in Multi-turn Dialogues (SYCON-Bench)*. Findings of EMNLP 2025. `arXiv:2505.23840`.
- Hong, K., Troynikov, A., & Huber, J. (2025). *Context Rot: How Increasing Input Tokens Impacts LLM Performance*. Chroma Research.
- Jaroslawicz, D., Whiting, B., Shah, P., & Maamari, K. (2025). *How Many Instructions Can LLMs Follow at Once? (IFScale)*. `arXiv:2507.11538`.
- Kim, O. (2025). *DETAIL Matters: Measuring the Impact of Prompt Specificity on Reasoning in Large Language Models*. `arXiv:2512.02246` (v1 preprint).
- Kwon, Y., Zhu, S., Bianchi, F., Zhou, K., & Zou, J. (2025). *ReasonIF: Large Reasoning Models Fail to Follow Instructions During Reasoning*. `arXiv:2510.15211`.
- Laban, P., Hayashi, H., Zhou, Y., & Neville, J. (2025). *LLMs Get Lost in Multi-Turn Conversation*. `arXiv:2505.06120`.
- Li, X., Yu, Z., Zhang, Z., Chen, X., Zhang, Z., Zhuang, Y., Sadagopan, N., & Beniwal, A. (2025). *When Thinking Fails: The Pitfalls of Reasoning for Instruction-Following in LLMs*. NeurIPS 2025 Spotlight. `arXiv:2505.11423`.
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). *Lost in the Middle: How Language Models Use Long Contexts*. TACL 2024. `arXiv:2307.03172`.
- Meincke, L., Mollick, E. R., Mollick, L., & Shapiro, D. (2025). *Prompting Science Report 2: The Decreasing Value of Chain of Thought in Prompting*. `arXiv:2506.07142`.
- Modarressi, A., et al. (2025). *NoLiMa: Long-Context Evaluation Beyond Literal Matching*. ICML 2025. `arXiv:2502.05167`.
- Pecher, B., Spiegel, M., Belanec, R., & Čegiň, J. (2026). *Revisiting Prompt Sensitivity in Large Language Models for Text Classification: The Role of Prompt Underspecification*. `arXiv:2602.04297`.
- Sharma, M., Perez, E., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024. `arXiv:2310.13548`.
- Sutton, R. (2019). *The Bitter Lesson*.
- Tang, L., Wei, K., Jiang, T., & Huang, R. (2026). *SPINE: Measuring LLM Sycophancy under Sustained Multi-Turn Pressure*. `arXiv:2609.09090`.
- Tang, Y., Tuncel, D., Koerner, C., & Runkler, T. (2025). *The Few-shot Dilemma: Over-prompting Large Language Models*. `arXiv:2509.13196`.
- Engineering & Safety Docs: Anthropic (*Effective Context Engineering for AI Agents*; *Claude 4 Prompting Best Practices*; *Effective Harnesses for Long-Running Agents*); OpenAI (*Reasoning Models Prompting Guide*; Sean Grove, *The New Code*, 2025); METR & Anthropic evaluations on reward hacking and specification gaming (2025–2026); Hyung Won Chung (*Don't Teach. Incentivize.*).
